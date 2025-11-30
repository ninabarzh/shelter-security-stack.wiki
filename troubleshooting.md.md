# Troubleshooting guide

**Common issues and solutions for the Shelter Security Stack**

---

## Old PC/server issues

### Zeek won't start

**Symptoms:**
- `zeekctl status` shows "crashed" or "stopped"
- No logs being generated
- Error messages about interface

**Solutions:**

**1. Check network interface:**
```bash
# See all interfaces
ip addr

# Your active interface with an IP will be something like:
# eth0, enp0s3, ens33, wlan0

# Update Zeek config
sudo nano /opt/zeek/etc/node.cfg

# Change interface line to match your actual interface:
[zeek]
type=standalone
host=localhost
interface=eth0    # <-- Change this

# Restart Zeek
sudo /opt/zeek/bin/zeekctl deploy
```

**2. Check permissions:**
```bash
# Zeek needs to capture packets
sudo setcap cap_net_raw,cap_net_admin=eip /opt/zeek/bin/zeek

# Restart
sudo /opt/zeek/bin/zeekctl deploy
```

**3. Check for conflicting processes:**
```bash
# Is another packet capture running?
sudo lsof -i

# Kill any conflicting processes
sudo killall tcpdump
```

**4. Check logs for specific errors:**
```bash
tail -50 /opt/zeek/logs/current/stderr.log
tail -50 /opt/zeek/logs/current/stdout.log
```

### Wazuh dashboard won't load

**Symptoms:**
- https://[server-ip] doesn't load
- "Connection refused" error
- Certificate warnings

**Solutions:**

**1. Check if Wazuh is running:**
```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard

# If any are not running:
sudo systemctl start wazuh-manager
sudo systemctl start wazuh-indexer
sudo systemctl start wazuh-dashboard
```

**2. Check firewall:**
```bash
sudo ufw status

# If port 443 not allowed:
sudo ufw allow 443/tcp
```

**3. Certificate issues:**
```bash
# Regenerate certificates if needed
cd /tmp
sudo bash wazuh-install.sh --generate-certs

# Restart services
sudo systemctl restart wazuh-dashboard
```

**4. Check disk space:**
```bash
df -h

# If / or /var is full, clean up:
sudo apt-get clean
sudo journalctl --vacuum-time=7d
find /opt/zeek/logs -mtime +30 -delete
```

**5. Reset admin password:**
```bash
# If you've forgotten the password
cd /usr/share/wazuh-dashboard
sudo ./bin/wazuh-dashboard-keystore remove password
sudo systemctl restart wazuh-dashboard
```

### High CPU/memory usage

**Symptoms:**
- System sluggish
- Services crashing
- Out of memory errors

**Solutions:**

**1. Check resource usage:**
```bash
top
# Press 'M' to sort by memory
# Press 'P' to sort by CPU

# Or use htop (more readable):
sudo apt-get install htop
htop
```

**2. Limit Zeek resource usage:**
```bash
# Reduce packet capture buffer
sudo nano /opt/zeek/etc/node.cfg

# Add:
[zeek]
type=standalone
host=localhost
interface=eth0
env_vars=ZEEK_MAX_MEM=2G
```

**3. Limit Wazuh/OpenSearch heap:**
```bash
# Edit heap size
sudo nano /etc/wazuh-indexer/jvm.options

# Set (for 4GB RAM system):
-Xms1g
-Xmx1g

# Restart
sudo systemctl restart wazuh-indexer
```

**4. Enable log rotation:**
```bash
# Zeek logs
echo "0 0 * * * find /opt/zeek/logs -mtime +30 -delete" | sudo crontab -

# Wazuh logs
sudo nano /var/ossec/etc/ossec.conf
# Find <logall> and set to no if too much
```

---

## Raspberry Pi issues

### Cannot connect to PiRogue WiFi

**Symptoms:**
- PiRogue WiFi network not visible
- Cannot connect to network
- Authentication failures

**Solutions:**

**1. Check if access point is running:**
```bash
# SSH into PiRogue
ssh pi@[pirogue-ip]

# Check WiFi interface
iwconfig wlan0

# Should show Mode:Master (AP mode)
# If not:
sudo systemctl restart hostapd
```

**2. Verify hostapd configuration:**
```bash
sudo nano /etc/hostapd/hostapd.conf

# Should have:
interface=wlan0
ssid=PiRogue-Analysis
wpa_passphrase=[your-password]

# Restart
sudo systemctl restart hostapd
```

**3. Check for channel conflicts:**
```bash
# Scan for other networks
sudo iwlist wlan0 scan | grep -E 'Channel|ESSID'

# Change channel if congested
sudo nano /etc/hostapd/hostapd.conf
# Change channel= to less congested channel (1, 6, or 11)
```

**4. Reset networking:**
```bash
sudo systemctl restart networking
sudo systemctl restart hostapd
sudo systemctl restart dnsmasq
sudo reboot
```

### PiRogue dashboard won't load

**Symptoms:**
- http://pirogue.local doesn't load
- Connection timeout
- Dashboard shows errors

**Solutions:**

**1. Check if web service is running:**
```bash
ssh pi@[pirogue-ip]

sudo systemctl status pirogue-dashboard
# If not running:
sudo systemctl start pirogue-dashboard
```

**2. Access by IP instead:**
```bash
# If .local doesn't resolve
http://192.168.1.11  # Use your actual IP
```

**3. Check logs:**
```bash
sudo journalctl -u pirogue-dashboard -n 50
```

**4. Reinstall dashboard:**
```bash
sudo apt-get install --reinstall pirogue-dashboard
```

### Cannot capture traffic

**Symptoms:**
- Device connects to WiFi but no capture
- Empty PiRogue dashboard
- No traffic visible

**Solutions:**

**1. Check intercept status:**
```bash
pirogue-intercept-gated status

# If not running:
pirogue-intercept-gated start
```

**2. Check iptables rules:**
```bash
sudo iptables -L -n -v
# Should see REDIRECT rules for traffic forwarding
```

**3. Verify IP forwarding:**
```bash
cat /proc/sys/net/ipv4/ip_forward
# Should return: 1

# If not:
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
```

**4. Check for disk space:**
```bash
df -h
# PCAP files can fill disk quickly

# Clean old captures:
find /var/log/pirogue -name "*.pcap" -mtime +7 -delete
```

---

## Pi-hole issues

### Domains not being blocked

**Symptoms:**
- Known stalkerware domains not blocked
- Pi-hole shows 0% blocking
- Devices bypass Pi-hole

**Solutions:**

**1. Check if Pi-hole is running:**
```bash
pihole status

# If not running:
pihole restartdns
```

**2. Verify devices using Pi-hole:**
```bash
# Check DNS queries
pihole -t

# This shows live queries
# If you don't see queries from other devices,
# they're not using Pi-hole as DNS
```

**3. Verify router DNS settings:**
- Access router admin (usually http://192.168.1.1)
- DHCP settings
- Primary DNS should be Pi-hole IP (e.g., 192.168.1.12)
- Save and reboot router

**4. Force devices to use Pi-hole:**
```bash
# On some devices, DNS is cached
# Flush DNS on client:

# Windows:
ipconfig /flushdns

# macOS:
sudo dscacheutil -flushcache

# Linux:
sudo systemd-resolve --flush-caches

# Android/iOS:
Toggle aeroplane mode or reboot
```

**5. Update blocklists:**
```bash
pihole -g
```

**6. Test blocking:**
```bash
# Query blocked domain
nslookup mspy.com

# Should return Pi-hole IP or 0.0.0.0
# If it returns real IP, Pi-hole not working
```

### Too many false positives

**Symptoms:**
- Legitimate sites blocked
- Apps don't work
- Client complaints about broken services

**Solutions:**

**1. Check query log:**
```bash
pihole -q [domain-that-broke]

# This shows if/why it was blocked
```

**2. Whitelist needed domains:**
```bash
pihole -w domain.com

# Or via web interface:
# Whitelist → Add domain
```

**3. Disable overly aggressive lists:**
```bash
# Access Pi-hole admin
# Group Management → Adlists
# Disable lists causing issues
# Update Gravity
```

**4. Common false positives:**
```bash
# Microsoft services
pihole -w msftconnecttest.com
pihole -w www.msftconnecttest.com

# Apple services
pihole -w captive.apple.com
pihole -w mask.icloud.com

# Android connectivity
pihole -w connectivitycheck.gstatic.com
```

---

## Network issues

### Devices can't reach each other

**Symptoms:**
- Cannot ping old PC from Pi
- Cannot access Wazuh dashboard
- Services can't communicate

**Solutions:**

**1. Verify IPs:**
```bash
# On each device
ip addr

# Note the IP addresses
# Should be on same subnet (e.g., 192.168.1.x)
```

**2. Test connectivity:**
```bash
# From old PC to PiRogue:
ping 192.168.1.11

# From PiRogue to old PC:
ping 192.168.1.10

# If ping fails, firewall issue
```

**3. Check firewall rules:**
```bash
# On old PC
sudo ufw status

# Allow from PiRogue:
sudo ufw allow from 192.168.1.11

# Or allow entire subnet:
sudo ufw allow from 192.168.1.0/24
```

**4. Check routing:**
```bash
ip route

# Should show:
# default via 192.168.1.1 dev eth0
# 192.168.1.0/24 dev eth0 proto kernel scope link
```

### No Internet access

**Symptoms:**
- Devices have local connectivity
- Cannot reach external sites
- "No internet" warnings

**Solutions:**

**1. Check gateway:**
```bash
ping 192.168.1.1  # Your router IP

# If fails, router issue
# Check physical connection
```

**2. Check DNS:**
```bash
ping 8.8.8.8  # Google DNS

# If this works but websites don't load:
# DNS issue

nslookup google.com
# Should resolve to IP address
```

**3. Check default route:**
```bash
ip route | grep default

# Should show:
# default via 192.168.1.1 dev eth0

# If missing:
sudo ip route add default via 192.168.1.1
```

**4. Check /etc/resolv.conf:**
```bash
cat /etc/resolv.conf

# Should have:
nameserver 192.168.1.12  # Pi-hole
# or
nameserver 1.1.1.1  # Cloudflare

# If empty or wrong:
echo "nameserver 1.1.1.1" | sudo tee /etc/resolv.conf
```

---

## Device analysis issues

### ADB won't connect (Android)

**Symptoms:**
- `adb devices` shows nothing
- "unauthorised" device
- Connection errors

**Solutions:**

**1. Enable USB debugging:**
- Settings → Developer Options → USB Debugging
- If Developer Options not visible:
  - Settings → About Phone
  - Tap "Build Number" 7 times

**2. Authorise computer:**
- Disconnect/reconnect USB
- On phone: "Allow USB debugging?"
- Check "Always allow from this computer"
- Tap OK

**3. Check USB cable:**
- Use data cable, not charging-only
- Try different USB port
- Try different cable

**4. Restart ADB server:**
```bash
adb kill-server
adb start-server
adb devices
```

**5. Check device drivers (if on Windows):**
- Install manufacturer's USB drivers
- Or install universal ADB drivers

---

## General system issues

### Services not starting after reboot

**Symptoms:**
- Zeek/Wazuh/Pi-hole down after restart
- Manual start required each time

**Solutions:**

**1. Enable services:**
```bash
sudo systemctl enable wazuh-manager
sudo systemctl enable wazuh-indexer
sudo systemctl enable wazuh-dashboard

# For Zeek (use cron):
(crontab -l 2>/dev/null; echo "@reboot /opt/zeek/bin/zeekctl deploy") | crontab -

# For Pi-hole:
sudo systemctl enable pihole-FTL
```

### Disk space full

**Symptoms:**
- "No space left on device" errors
- Services crashing
- Cannot create files

**Solutions:**

**1. Check disk usage:**
```bash
df -h
du -sh /var/log/*
du -sh /opt/zeek/logs/*
```

**2. Clean up Zeek logs:**
```bash
# Delete logs older than 30 days
find /opt/zeek/logs -type f -mtime +30 -delete

# Or keep only current:
cd /opt/zeek/logs
rm -rf [old-date-directories]
```

**3. Clean up system logs:**
```bash
sudo journalctl --vacuum-time=7d
sudo apt-get clean
sudo apt-get autoclean
```

---

## Getting help

### Support Channels

- **This repository**: Open an issue with logs/details
- **Zeek**: https://community.zeek.org/
- **Wazuh**: https://documentation.wazuh.com/
- **Pi-hole**: https://discourse.pi-hole.net/
- **PiRogue**: https://pts-project.org/docs/

### Emergency Contacts (Safety Issues)

**United Kingdom**

- **Emergency Services (UK)**: 999
- **National Domestic Violence Helpline**: 0808 2000 247
- **Women's Aid**: [Women's Aid](https://www.womensaid.org.uk/) (https://www.womensaid.org.uk/)

**France**

* **Urgences (police / ambulance / pompiers)** : **17** ou **112**
* **Violences faites aux femmes (écoute, information, orientation)** : **3919** (gratuit, 24/7)
* **Associations d’aide et d’accompagnement** : [[Solidarité Femmes](https://www.solidaritefemmes.org/)] (https://www.solidaritefemmes.org/)

**Nederland**

* **Noodnummer (politie / ambulance / brandweer)** : **112**
* **Veilig Thuis (huiselijk geweld & kindermishandeling)** : **0800‑2000** (gratis, 24/7)
* **Informatie en regionale ondersteuning** : [[veiligthuis.nl](https://www.veiligthuis.nl/)] (https://www.veiligthuis.nl/)

**España**

* **Emergencias (policía / ambulancia / bomberos / urgencias)** : **112**
* **Violencia de género / doméstica (asesoramiento y orientación)** : **016** (gratuito, confidencial, 24h)
* **Acceso a refugios y apoyo social** : a través del **016**

**Deutschland**

* **Notruf / Polizei / Rettungsdienst** : **112** (Rettungsdienst / Feuerwehr), **110** (Polizei)
* **Hilfetelefon Gewalt gegen Frauen** : **08000 116 016** (kostenlos, anonym, 24/7)
* **Beratung, Krisenintervention, Vermittlung zu Frauenhäusern** : über das Hilfetelefon

**Türkiye**

* **Acil durum (ambulans / polis / itfaiye)** : **112**
* **Aile, Kadın, Çocuk ve Engelli Sosyal Hizmet Danışma Hattı (ALO 183)** : **183** (ücretsiz, 24/7)
* **Şiddet durumunda danışmanlık, barınma ve sosyal destek** : ALO 183 üzerinden

---

**When in doubt, check the logs. Most issues leave traces in `/var/log/` or service-specific log directories.**
