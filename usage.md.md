# Daily usage guide

**For shelter staff conducting device analysis**

---

## When to analyse a device

### Red flag situations

- Client reports partner knows things they shouldn't (location, messages, calls)
- Partner quotes private conversations verbatim
- Client feels they're being tracked but can't prove it
- Phone behaves strangely (warm, battery drain, apps opening)
- Client is planning to leave abuser (pre-safety check)

---

## Phone analysis workflow

### Step 1: Initial conversation (5 mins)

**What to ask:**
- "What makes you think you're being tracked?"
- "Does anyone else have physical access to your phone?"
- "Have you noticed any unusual apps or behaviour?"
- "Are you still living with the person you're concerned about?"

**Safety note:** If client is still with abuser, be careful about changing anything on the phone. Removing stalkerware before they're safe can escalate danger.

### Step 2: PiRogue network analysis (30 mins)

**Setup:**
1. Have client bring their phone to private room
2. Tell them we're going to check their phone's internet activity
3. Ensure room is private (no windows/recording)

**Connect to PiRogue:**
```bash
# On PiRogue Pi, start analysis
pirogue-intercept-gated start

# Have client connect phone to PiRogue WiFi
# SSID: PiRogue-Analysis
# Password: (see config/passwords.txt)
```

**During capture (10 minutes):**
- Have client use phone normally
- Open messaging apps (WhatsApp, Signal, SMS)
- Check email
- Browse social media
- Make a phone call if possible
- Use any suspicious apps

**Review results:**
```bash
# Access PiRogue dashboard
http://pirogue.local

# Look for:
# - Red flags: Unknown apps connecting
# - Beaconing: Regular connections when phone "idle"
# - Known stalkerware domains
# - Unusual data uploads
# - Hidden services running

# Stop capture
pirogue-intercept-gated stop

# Report automatically saved with timestamp
```

### Step 3: Manual device inspection

#### Android devices

**Enable Developer Options:**
1. Settings → About Phone
2. Tap "Build Number" 7 times
3. Settings → Developer Options → USB Debugging → ON

**Check via ADB:**
```bash
# Connect phone via USB to PiRogue/PC
adb devices

# List all installed apps (including hidden)
adb shell pm list packages -3 | sort > apps.txt

# Look for suspicious names:
# - com.android.systemupdate
# - com.google.update  
# - com.system.service
# - Generic names like "Device Health"

# Check disabled apps (hidden from launcher)
adb shell pm list packages -d

# Check apps with device admin
adb shell dumpsys device_policy

# Battery drain analysis
adb shell dumpsys batterystats --charged
```

**Manual inspection checklist:**
- [ ] Settings → Apps → Show system apps
- [ ] Look for apps with generic names
- [ ] Settings → Security → Device administrators
- [ ] Settings → Accessibility → Check enabled services
- [ ] Settings → Apps → Special access → Battery optimisation (exempted apps)
- [ ] Recent apps: Look for unfamiliar apps
- [ ] Settings → Google → Manage Google Account → Security → Your devices

#### iOS devices

**Manual inspection checklist:**
- [ ] Settings → Privacy & Security → Location Services (all apps)
- [ ] Settings → Privacy & Security → Tracking (disable all)
- [ ] Settings → [Name] → Find My → Share My Location (verify settings)
- [ ] Settings → [Name] → Password & Security → Devices with access
- [ ] Settings → Screen Time → Check if monitored remotely
- [ ] Settings → General → VPN & Device Management (unknown profiles?)
- [ ] Settings → [Name] → iCloud → Check linked devices
- [ ] Settings → [Name] → Family Sharing (verify members)

### Step 4: Document everything

**Take screenshots of:**
- Suspicious apps list
- Unusual permissions
- Unknown devices in accounts
- PiRogue analysis results

**Save evidence:**
```bash
# Export from PiRogue
cd /opt/shelter-security/scripts
sudo ./export-evidence.sh client-name

# This creates timestamped archive:
# /opt/shelter-security/evidence/client-name/YYYYMMDD-HHMMSS.tar.gz
```

### Step 5: Determine next steps

**If NO stalkerware found:**
- Explain what you checked
- Provide general safety tips
- Offer to recheck anytime

**If stalkerware SUSPECTED:**
- Do NOT delete yet if client still with abuser
- Document everything
- Contact domestic violence advocate
- Create safety plan first

**If stalkerware CONFIRMED:**
- See [EMERGENCY.md](EMERGENCY.md) for removal protocol
- Coordinate with advocate
- Ensure client has safe place to go
- Only remove once client is safe

---

## Dashboard monitoring

### Daily dashboard checks (10 mins/day)

**Wazuh Dashboard**
```
URL: https://your-old-pc-ip
Username: admin
Password: (see config/passwords.txt)

Check these views:
1. Security Events → Last 24 hours
2. Threat Detection → Stalkerware rules
3. Vulnerability Detection → Outdated apps
```

**Pi-hole Dashboard**
```
URL: http://pi.hole/admin

Check:
1. Queries blocked (should be 15-30%)
2. Top blocked domains (stalkerware domains?)
3. Query log → Search for "mspy", "flexispy", etc.
```

**Zeek Logs**
```bash
# SSH into old PC
ssh user@old-pc-ip

# Check for stalkerware notices
tail -f /opt/zeek/logs/current/notice.log | grep -i stalkerware

# Review stalkerware-specific log
tail -f /opt/zeek/logs/current/stalkerware.log
```

---

## Alert response

### When you get an alert

**Wazuh sends alerts for:**
- Known stalkerware domain contacted
- Beaconing pattern detected
- Multiple indicators from one device

**What to do:**

1. **Identify the device**
   - Check IP address in alert
   - Match to client phone (check PiRogue logs)

2. **Assess urgency**
   - Single alert: Monitor
   - Multiple alerts: Investigate immediately
   - "CONFIRMED" alerts: Contact client NOW

3. **Contact client discretely**
   - Do NOT call/text if they're with abuser
   - Use pre-arranged safe contact method
   - Schedule in-person visit

4. **Document in case file**
```bash
   # Add to client's evidence folder
   cp /var/ossec/logs/alerts/alerts.log \
      /opt/shelter-security/evidence/client-name/
```

---

## Weekly tasks

**Monday: System Health Check (15 mins)**
```bash
# Update stalkerware indicators
cd /opt/shelter-security
sudo ./scripts/update-indicators.sh

# Check disk space
df -h

# Verify all services running
systemctl status wazuh-manager
/opt/zeek/bin/zeekctl status
pihole status
```

**Friday: Evidence backup (10 mins)**
```bash
# Backup all evidence
sudo ./scripts/backup.sh

# Store backup on external drive
# Keep for legal/court purposes
```

---

## Common findings & what they mean

### "Beaconing Detected"
**What it means:** Device is regularly "phoning home" to a server, even when screen is off.

**Could be:**
- Legitimate: App updates, email sync
- Suspicious: Stalkerware reporting location

**Action:** Check what app/domain it's connecting to. If unknown, investigate.

### "Known Stalkerware Domain"
**What it means:** Device contacted a confirmed stalkerware C2 server.

**This is:** High confidence stalkerware present

**Action:** Follow emergency protocol immediately.

### "Suspicious Android Package"
**What it means:** App name suggests it's trying to hide (e.g., "System Update").

**Could be:**
- Legitimate: Some vendors use generic names
- Suspicious: Stalkerware disguising itself

**Action:** Google the exact package name. If no legitimate results, investigate.

### "Excessive Location Queries"
**What it means:** Device is checking location services very frequently.

**Could be:**
- Legitimate: Navigation app running
- Suspicious: Stalkerware tracking location

**Action:** Ask client if they had maps/navigation open. If not, investigate.

---

## Who to call

**Client safety concerns:**
- National DV Hotline: [Add your national line]
- Local DV advocate: [Add your contact]

**Technical issues:**
- Check [troubleshooting](troubleshooting.md)
- [GitHub issues](https://github.com/ninabarzh/shelter-security-stack/issues)

**Legal/evidence questions:**
- Legal advocate: [Add your contact]
- Police liaison: [Add your contact]

---

## Tips for success

**Do:**
- ✅ Explain what you are doing in plain language
- ✅ Get verbal consent before analysing device
- ✅ Keep analysis private (no observers)
- ✅ Document everything
- ✅ Coordinate with DV advocates
- ✅ Prioritise client safety over evidence collection

**Don't:**
- ❌ Delete stalkerware without safety plan
- ❌ Contact abuser or confront about spyware
- ❌ Share findings over phone/text if client at risk
- ❌ Rush client into decisions
- ❌ Promise absolute certainty ("We checked everything")
- ❌ Use jargon - speak plainly

---

## Additional resources

- [Detection](detection.md) - Detailed indicators
- [Emergency](emergency.md) - Stalkerware removal protocol
* [Behavioural indicators checklist](behavioural-indicators.md)
* [Android device inspection checklist](android-inspection.md)
* [iOS device inspection checklist](ios-inspection.md)

---

**Detection is both science and art. Trust the tools, but also trust the client.**