# Setup Guide

**Installation instructions for the Shelter Security Stack**

---

## Before you start

### What You Need

**Hardware:**
- [ ] 1 Raspberry Pi 4 or 5 (4GB+ RAM) with power supply
- [ ] 1 MicroSD card (32GB or larger)
- [ ] 1 old PC/laptop (4GB+ RAM minimum, 8GB recommended)
- [ ] Ethernet cables
- [ ] Optional: Second Raspberry Pi for Pi-hole

**Downloads:**
- [ ] This repository: `git clone git@github.com:ninabarzh/shelter-security-stack.git`
- [ ] Balena Etcher: https://etcher.balena.io/
- [ ] PiRogue OS: https://github.com/PiRogueToolSuite/pirogue-os/releases/latest

**Information you will need:**
- [ ] Your network's router IP (usually 192.168.1.1)
- [ ] Available IP addresses for devices
- [ ] WiFi password for your network (to set up PiRogue)

### Time Required
- **Old PC Setup:** 45-60 minutes
- **PiRogue Setup:** 30-45 minutes
- **Pi-hole Setup (optional):** 20-30 minutes
- **Configuration & Testing:** 30 minutes

**Total: 2-3 hours for complete setup**

---

## Part 1: Old PC Setup (Zeek + Wazuh)

### Step 1: Prepare the PC

**Install Ubuntu Server (if not already installed):**

1. Download Ubuntu Server 22.04 LTS: https://ubuntu.com/download/server
2. Create bootable USB with Balena Etcher
3. Boot PC from USB and follow installer
4. **Important setup choices:**
   - Install OpenSSH server: **YES**
   - Minimal installation: **NO** (we need full)
   - Username: `shelter` (or your preference)
   - Hostname: `security-server`

### Step 2: Initial Configuration

Connect to the PC (directly or via SSH):

```bash
# If using SSH from another computer:
ssh shelter@192.168.1.10

# Update system
sudo apt update
sudo apt upgrade -y

# Install git
sudo apt install -y git

# Clone this repository
cd /opt
sudo git clone git@github.com:ninabarzh/shelter-security-stack.git shelter-security
sudo chown -R $USER:$USER /opt/shelter-security
cd /opt/shelter-security
```

### Step 3: Configure Network Settings

```bash
# Edit network configuration
nano config/network-settings.conf

# Update these settings:
# - old_pc.ip_address (your chosen static IP)
# - old_pc.interface (run 'ip addr' to find)
# - network.gateway (your router IP)
# - shelter.* (your shelter information)
```

### Step 4: Run Installation

```bash
# Make setup script executable
chmod +x setup-server.sh

# Run installation (takes 15-20 minutes)
sudo ./setup-server.sh

# SAVE THE PASSWORDS IT DISPLAYS!
# They're also in: /opt/shelter-security/config/passwords.txt
```

### Step 5: Verify Installation

```bash
# Check Zeek is running
sudo /opt/zeek/bin/zeekctl status
# Should show: "zeek ... running"

# Check Wazuh is running
sudo systemctl status wazuh-manager
# Should show: "active (running)"

# Access Wazuh dashboard in web browser:
# https://[OLD-PC-IP]
# Username: admin
# Password: (from passwords.txt)
```

**Old PC setup complete!**

---

## Part 2: PiRogue Setup (Raspberry Pi)

### Step 1: Flash PiRogue OS

1. **Download PiRogue OS image:**
   - Visit: https://github.com/PiRogueToolSuite/pirogue-os/releases/latest
   - Download: `pirogue-os-[version].img.xz`

2. **Flash to MicroSD card:**
   - Open Balena Etcher
   - Select PiRogue OS image
   - Select your MicroSD card
   - Flash!

3. **First boot:**
   - Insert MicroSD into Raspberry Pi
   - Connect Pi to ethernet (to your router)
   - Connect power
   - Wait 2-3 minutes for first boot

### Step 2: Connect to PiRogue

**Find the Pi's IP address:**

Option A - Check your router's connected devices

Option B - Scan network:
```bash
# From another computer
sudo nmap -sn 192.168.1.0/24 | grep -B 2 "Raspberry Pi"
```

**Connect via SSH:**
```bash
# Default credentials (change immediately!)
ssh pi@[PIROGUE-IP]
# Password: raspberry

# Change password
passwd
```

### Step 3: Configure PiRogue

```bash
# Run PiRogue configuration
sudo pirogue-admin-client configure

# You'll be prompted for:
# - Network mode: Choose "Access Point" (WiFi analysis mode)
# - WiFi SSID: PiRogue-Analysis (or your choice)
# - WiFi Password: [SECURE PASSWORD]
# - Ethernet interface: eth0 (usually)
# - WiFi interface: wlan0 (usually)
# - Static IP: 192.168.1.11 (from your config)
```

### Step 4: Set Up Static IP

```bash
# Edit network configuration
sudo nano /etc/dhcpcd.conf

# Add at the end:
interface eth0
static ip_address=192.168.1.11/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1

# Save and exit (Ctrl+X, Y, Enter)

# Reboot
sudo reboot
```

### Step 5: Access PiRogue Dashboard

Wait 2 minutes after reboot, then:

```
Web Interface: http://pirogue.local
         or    http://192.168.1.11

Default login: admin
Default password: PiRogue
(Change immediately in Settings!)
```

### Step 6: Connect PiRogue to Wazuh (Optional)

```bash
# SSH back into PiRogue
ssh pi@192.168.1.11

# Configure logging to send to Wazuh
sudo nano /etc/rsyslog.d/50-pirogue.conf

# Add:
*.* @@192.168.1.10:514

# Restart rsyslog
sudo systemctl restart rsyslog
```

**PiRogue setup complete!**

---

## Part 3: Pi-hole Setup (Optional Second Pi)

### Step 1: Prepare Second Pi

1. Flash Raspberry Pi OS Lite to MicroSD
2. Boot Pi and connect via ethernet
3. Find IP and SSH in: `ssh pi@[IP]`
4. Change password: `passwd`

### Step 2: Set Static IP

```bash
sudo nano /etc/dhcpcd.conf

# Add at the end:
interface eth0
static ip_address=192.168.1.12/24
static routers=192.168.1.1
static domain_name_servers=1.1.1.1 1.0.0.1

# Save and reboot
sudo reboot
```

### Step 3: Install Pi-hole

```bash
# Copy setup script from repository
scp /opt/shelter-security/setup-pihole.sh pi@192.168.1.12:~/

# Or download directly on Pi:
cd ~
wget git@github.com:ninabarzh/shelter-security-stack.git/setup-pihole.sh
chmod +x setup-pihole.sh

# Run installation
sudo ./setup-pihole.sh

# Follow prompts:
# - Static IP: 192.168.1.12
# - Gateway: 192.168.1.1
# - Upstream DNS: 1.1.1.1 (Cloudflare)
# - Blocklists: Yes (default)
# - Web interface: Yes
# - Web server: Yes
# - Logging: Yes

# SAVE THE PASSWORD DISPLAYED!
```

### Step 4: Configure Router to Use Pi-hole

**This makes ALL devices on the network use Pi-hole:**

1. Access your router's admin page (usually http://192.168.1.1)
2. Find DHCP settings
3. Change "DNS Server" to: `192.168.1.12` (Pi-hole's IP)
4. Save changes
5. Reboot router

**Test Pi-hole is working:**
```bash
# From any device
nslookup google.com

# Should show Pi-hole's IP as the resolver
```

**Pi-hole setup complete!**

---

## Part 4: Final Configuration

### Step 1: Apply Network Configuration

On the old PC:

```bash
cd /opt/shelter-security

# Edit if you haven't already
nano config/network-settings.conf

# Apply configuration
sudo ./apply-config.sh

# This updates:
# - Zeek to monitor correct interface
# - Wazuh to accept logs from PiRogue
# - Network settings across all systems
```

### Step 2: Test Connectivity

**From old PC:**
```bash
# Can reach PiRogue?
ping 192.168.1.11

# Can reach Pi-hole?
ping 192.168.1.12

# Zeek seeing traffic?
sudo /opt/zeek/bin/zeekctl status
tail -f /opt/zeek/logs/current/conn.log

# Should see connections scrolling by
```

**From PiRogue:**
```bash
# Can reach old PC?
ping 192.168.1.10

# WiFi AP working?
iwconfig wlan0
# Should show SSID: PiRogue-Analysis
```

### Step 3: Test Phone Analysis

1. **Connect test phone to PiRogue WiFi**
   - SSID: PiRogue-Analysis
   - Password: (from setup)

2. **Start capture:**
   ```bash
   # SSH to PiRogue
   ssh pi@192.168.1.11
   
   # Start gated capture
   pirogue-intercept-gated start
   ```

3. **Use phone normally for 2 minutes**
   - Browse websites
   - Open apps
   - Check email

4. **View results:**
   - Open: http://pirogue.local
   - Review captured traffic
   - Check for any alerts

5. **Stop capture:**
   ```bash
   pirogue-intercept-gated stop
   ```

### Step 4: Test Detection Systems

**Test Zeek stalkerware detection:**
```bash
# On old PC
cd /opt/shelter-security

# Test with known stalkerware domain
dig @8.8.8.8 mspy.com

# Check Zeek logs
tail -f /opt/zeek/logs/current/notice.log

# Should see stalkerware alert
```

**Test Wazuh alerts:**
```bash
# Open Wazuh dashboard
https://192.168.1.10

# Go to: Security Events
# Should see "Stalkerware DNS Query" alert
```

**Test Pi-hole blocking:**
```bash
# From any device
nslookup mspy.com

# Should return blocked (0.0.0.0 or Pi-hole IP)

# Check Pi-hole dashboard
http://pi.hole/admin

# Should show query was blocked
```

**If all tests pass, system is fully operational!**

---

## Part 5: Staff training

### Create Training Materials

1. **Print these checklists:**
   - android-inspection.md
   - ios-inspection.md
   - behavioural-indicators.md

2. **Prepare training session:**
   - 2 hours minimum
   - Hands-on with test phone
   - Walk through analysis workflow
   - Practice evidence collection

3. **Key training topics:**
   - When to analyze a device
   - How to use PiRogue
   - How to read dashboard alerts
   - What to look for on Android/iOS
   - Safety planning FIRST
   - Evidence preservation
   - Emergency response protocol

### Training Checklist

Staff member should be able to:
- [ ] Connect phone to PiRogue WiFi
- [ ] Start/stop capture session
- [ ] Interpret PiRogue dashboard results
- [ ] Enable Developer Mode on Android
- [ ] Use ADB to list installed apps
- [ ] Check iOS Find My settings
- [ ] Recognize suspicious apps
- [ ] Export evidence properly
- [ ] Know when to call advocate
- [ ] Understand safety comes first

---

## Part 6: Security Hardening

### Secure the Old PC

```bash
# Change SSH port (optional but recommended)
sudo nano /etc/ssh/sshd_config
# Change: Port 22 → Port 2222
sudo systemctl restart ssh

# Enable firewall
sudo ufw allow 2222/tcp  # SSH (if you changed port)
sudo ufw allow 443/tcp   # Wazuh dashboard
sudo ufw enable

# Automatic security updates
sudo apt install unattended-upgrades
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

### Secure PiRogue

```bash
# Change default admin password
# Via web interface: Settings → Change Password

# Change SSH password (already done in setup)

# Disable SSH password auth (use keys only)
sudo nano /etc/ssh/sshd_config
# Set: PasswordAuthentication no
# Then: sudo systemctl restart ssh
```

### Secure Pi-hole

```bash
# Change web interface password
pihole -a -p

# Update regularly
pihole -up
```

### Physical Security

- [ ] Keep all devices in locked IT closet
- [ ] Label devices clearly
- [ ] Document device serial numbers
- [ ] Restrict physical access to trained staff
- [ ] Keep backup of passwords.txt in safe

---

## Troubleshooting

### Old PC Issues

**Zeek won't start:**
```bash
# Check interface name
ip addr

# Update Zeek config
sudo nano /opt/zeek/etc/node.cfg
# Set correct interface

# Deploy
sudo /opt/zeek/bin/zeekctl deploy
```

**Wazuh dashboard won't load:**
```bash
# Check if service is running
sudo systemctl status wazuh-manager

# Restart if needed
sudo systemctl restart wazuh-manager

# Check firewall
sudo ufw status
# Port 443 should be allowed
```

### PiRogue Issues

**Can't connect to WiFi:**
- Check phone is using correct password
- Verify Pi WiFi AP is running: `iwconfig wlan0`
- Restart PiRogue: `sudo reboot`

**Dashboard won't load:**
- Try http://192.168.1.11 instead of http://pirogue.local
- Check Pi is connected to network: `ping 8.8.8.8`

### Pi-hole Issues

**Devices not using Pi-hole:**
- Check router DHCP DNS setting
- Some devices cache DNS - reboot them
- Check Pi-hole is running: `pihole status`

**Blocking too much:**
- Whitelist needed domains: `pihole -w domain.com`
- Review query log for false positives

### General Network Issues

**Devices can't reach each other:**
```bash
# Check IPs are correct
ip addr

# Ping test
ping 192.168.1.10  # Old PC
ping 192.168.1.11  # PiRogue
ping 192.168.1.12  # Pi-hole

# Check routing
ip route
```

**No internet access:**
- Check gateway is correct: `ip route | grep default`
- Check DNS: `cat /etc/resolv.conf`
- Test external connectivity: `ping 8.8.8.8`

---

## Setup checklist

### Hardware
- [ ] Old PC running with Zeek + Wazuh
- [ ] Raspberry Pi running PiRogue
- [ ] Optional: Second Pi running Pi-hole
- [ ] All devices have static IPs
- [ ] All devices connected to network

### Software
- [ ] Zeek 8.0.4 installed and running
- [ ] Wazuh 4.14.1 installed and running
- [ ] PiRogue v2 configured and accessible
- [ ] Pi-hole v6.4 installed (if using)
- [ ] Stalkerware detection rules loaded
- [ ] Blocklists active

### Configuration
- [ ] Network settings configured
- [ ] Zeek monitoring correct interface
- [ ] Wazuh receiving logs from Zeek
- [ ] PiRogue WiFi AP working
- [ ] Pi-hole set as network DNS (if using)
- [ ] Passwords saved securely

### Testing
- [ ] Can connect phone to PiRogue WiFi
- [ ] PiRogue captures traffic
- [ ] Zeek detects stalkerware domains
- [ ] Wazuh shows alerts
- [ ] Pi-hole blocks domains
- [ ] Evidence export works

### Documentation
- [ ] Passwords documented
- [ ] Network diagram created
- [ ] Staff trained on usage
- [ ] Checklists printed
- [ ] Emergency contacts updated

### Ongoing
- [ ] Daily monitoring scheduled
- [ ] Weekly updates scheduled
- [ ] Monthly evidence backup
- [ ] Quarterly staff refresher training

---

**Congratulations! Your Shelter Security Stack is operational.**

Next steps:
1. Read [USAGE](USAGE.md) for daily operations
2. Print checklists for staff
3. Schedule first staff training session
4. Test with a real device analysis

**You're now equipped to detect stalkerware and help keep survivors safe.**
