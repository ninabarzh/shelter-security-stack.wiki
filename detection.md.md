# Detection guide

**Stalkerware indicators and detection methods**

---

## Overview

- What stalkerware is and how it works
- Technical indicators of compromise
- Manual detection methods
- Automated detection via our stack
- What to look for during analysis

---

## Understanding stalkerware

### What is stalkerware?

Stalkerware (also called spouseware or intimate partner surveillance software) is technology used by abusers to monitor, track, and control survivors of domestic abuse. Unlike traditional malware:

- It's commercially sold and marketed
- Often marketed as "parental monitoring" or "employee tracking"
- Requires physical access to install
- Designed to be hidden and undetectable
- Specifically tracks location, messages, calls, photos

### How stalkerware works

**Installation:**
1. Abuser gains physical access to phone
2. Installs app (often requires disabling security settings)
3. App hides itself from app drawer
4. Abuser receives data on their device/web dashboard

**Data Collection:**
- Real-time GPS location
- Text messages (SMS, WhatsApp, Signal, etc.)
- Call logs and recordings
- Photos and videos
- Browsing history
- Social media messages
- Keystrokes (passwords, searches)
- Ambient audio/camera access

**Communication:**
- Regular "beaconing" to C2 server
- Uploads collected data
- Receives commands from abuser
- Uses mobile data in background

### Legal status (UK)

- Installing stalkerware without consent: **ILLEGAL** (Computer Misuse Act 1990)
- Using stalkerware to monitor partner: **ILLEGAL** (Protection from Harassment Act 1997)
- Can be evidence for: Harassment, coercive control, stalking charges
- Maximum sentence: 5 years imprisonment

---

## Detection methods

### Tier 1: Network Analysis (PiRogue - Most Reliable)

**Why this works:**
- Stalkerware MUST communicate with C2 server
- Network traffic can't be hidden
- Shows behaviour even if app is disguised

**What PiRogue detects:**
- Connections to known stalkerware domains
- Beaconing patterns (regular connections)
- Unusual data uploads
- Hidden background activity
- TLS/SSL connections to suspicious servers

**How to use:**
1. Connect device to PiRogue WiFi
2. Capture traffic for 10+ minutes
3. Review dashboard for red flags
4. Look for unknown outbound connections

**Confidence level:** HIGH (if stalkerware domains detected)

---

### Tier 2: Android Manual Inspection

**Key areas to check:**

#### 1. Installed Applications
```bash
adb shell pm list packages -3 | sort
```

**Red flags:**
- Apps with generic names: "System Update", "Device Health"
- Apps ending in suspicious packages: `com.android.systemupdate`
- Duplicates of system apps
- Apps with no icon in launcher

#### 2. Device Administrators
```bash
adb shell dumpsys device_policy
```

**What to look for:**
- Apps that shouldn't have device admin (calculators, games, etc.)
- Unknown admin apps
- Multiple admin apps

**Why it matters:** Device admin prevents uninstallation and grants extensive permissions.

#### 3. Accessibility Services
```bash
adb shell settings get secure enabled_accessibility_services
```

**Red flags:**
- Unknown apps using accessibility
- Apps that don't need accessibility (wallpaper apps, etc.)

**Why it matters:** Accessibility can capture all screen content, keystrokes, and app activity.

#### 4. App Permissions
```bash
adb shell dumpsys package [PACKAGE_NAME] | grep permission
```

**Check for apps with ALL of:**
- Location (fine + coarse)
- SMS read/send
- Call logs
- Contacts
- Camera
- Microphone
- Storage

**Legitimate apps** rarely need all these permissions.

#### 5. Battery Stats
```bash
adb shell dumpsys batterystats --charged
```

**Look for:**
- Apps consuming battery when phone idle
- Unknown processes with high battery usage
- Apps running constantly in background

#### 6. Data Usage
Check: Settings → Network & Internet → Data usage → App data usage

**Red flags:**
- Unknown apps using data
- Apps uploading when phone locked
- Excessive background data

---

### Tier 3: iOS Manual Inspection

**Key areas to check:**

#### 1. Configuration Profiles
**Settings → General → VPN & Device Management**

**CRITICAL:** Any unknown configuration profile is **HIGH PRIORITY**

**Red flags:**
- Profiles with generic names
- Profiles installed without user knowledge
- Expiration dates years in future
- Profiles that can't be removed

**Why it matters:** Profiles can install apps, track location, intercept traffic, and grant remote access.

#### 2. Find My & Location Sharing
**Settings → [Name] → Find My**

**Check:**
- Is "Share My Location" enabled?
- Who is it shared with?
- Does client recognise all people?

**Settings → Privacy & Security → Location Services**

**Review each app:**
- Does it need location?
- "Always" should be rare
- Unknown apps with location?

#### 3. Family Sharing
**Settings → [Name] → Family Sharing**

**Critical checks:**
- Who is the organiser?
- Does client recognise all members?
- What's being shared? (Purchases, Location, Storage)

**Why it matters:** Family organiser can see location, purchase history, and control settings.

#### 4. Screen Time Restrictions
**Settings → Screen Time**

**Red flags:**
- Screen Time managed remotely
- "This is your child's device" message
- Restrictions client didn't set
- Unknown "parent" account

#### 5. Apple ID Devices
**Settings → [Name] → Scroll to devices**

**Check each device:**
- Does client recognise it?
- When was last activity?
- Remove any unknown devices

**Why it matters:** All devices with Apple ID can access iCloud data (photos, messages, backups).

#### 6. Message/Call Forwarding
**Settings → Messages → Text Message Forwarding**
**Settings → Phone → Call Forwarding**

**Check:**
- Are messages forwarded to other devices?
- Are calls forwarded?
- Does client recognise forwarding numbers?

---

## Specific stalkerware indicators

### Commercial stalkerware apps

**Common names (often disguised):**

**Android:**
- mSpy - "System Update", "Google Services Update"
- FlexiSPY - "SyncManager", "Update Service"
- Cocospy - "System Core"
- Spyzie - "Android System"
- Cerberus - Hidden with custom icon
- Highster Mobile - "Update Service"

**iOS:**
- Usually via configuration profiles
- Jailbreak required for full stalkerware
- Or via iCloud/Family Sharing abuse

**Package name patterns (Android):**
com.android.systemupdate
com.google.update
com.system.service
com.android.settings.service
com.security.update

---

## Using the detection stack

### What Each Component Detects

**Zeek (Network Layer):**
- DNS queries to stalkerware domains
- TLS connections to C2 servers
- Beaconing patterns
- HTTP API calls
- Data exfiltration

**Wazuh (Correlation):**
- Multiple indicators from same device
- Temporal patterns (activity at unusual times)
- Correlation across network
- Severity scoring

**Pi-hole (DNS Layer):**
- Blocks stalkerware domains
- Logs attempted connections
- Shows query patterns
- Prevents C2 communication

**PiRogue (Device Layer):**
- Full packet capture
- TLS interception (if enabled)
- App behaviour analysis
- Real-time monitoring
- Evidence collection

### Interpreting alerts

**Alert Levels (Wazuh):**

**Level 12-15 (Critical):**
- Known stalkerware domain contacted
- Multiple indicators present
- HIGH CONFIDENCE - Investigate immediately

**Level 8-11 (High):**
- Suspicious behaviour patterns
- Beaconing detected
- Single indicator present
- MEDIUM CONFIDENCE - Further investigation

**Level 4-7 (Medium):**
- Unusual network activity
- Excessive location queries
- LOW CONFIDENCE - Monitor

**What to do with each level:**

* **Critical:** Follow EMERGENCY.md protocol immediately
* **High:** Conduct full device inspection
* **Medium:** Note in file, monitor for additional indicators

---

## Testing detection

**Test your stack is working:**

1. **Test DNS blocking:**
```bash
nslookup mspy.com
# Should return blocked (0.0.0.0 or Pi-hole IP)
```

2. **Test Zeek detection:**
```bash
dig @8.8.8.8 flexispy.com
# Check: tail -f /opt/zeek/logs/current/notice.log
# Should see stalkerware alert
```

3. **Test Wazuh alerts:**
- Trigger test alert
- Check Wazuh dashboard
- Should see "Stalkerware DNS Query" event

4. **Test PiRogue:**
- Connect test phone
- Visit stalkerware site in browser
- Should appear in capture

---

## Staff Training Checklist

Staff member should be able to:

**Technical Skills:**
- [ ] Connect phone to PiRogue WiFi
- [ ] Start/stop PiRogue capture
- [ ] Read PiRogue dashboard
- [ ] Enable Android Developer Mode
- [ ] Use basic ADB commands
- [ ] Check iOS Find My settings
- [ ] Identify configuration profiles

**Analysis Skills:**
- [ ] Recognise suspicious app names
- [ ] Identify beaconing patterns
- [ ] Read Wazuh alerts
- [ ] Distinguish false positives
- [ ] Assess confidence levels

**Safety Skills:**
- [ ] Understand when NOT to analyse
- [ ] Know when to call advocate
- [ ] Proper evidence handling
- [ ] Emergency response protocol
- [ ] Client safety prioritisation

---

## Resources

**Stalkerware Reference Lists:**
- Coalition Against Stalkerware: https://stopstalkerware.org/
- Echap indicators: https://github.com/AssoEchap/stalkerware-indicators
- Our reference files: `/opt/shelter-security/reference/`

**Technical Resources:**
- PiRogue documentation: https://pts-project.org/docs/
- Zeek documentation: https://docs.zeek.org/
- Wazuh documentation: https://documentation.wazuh.com/

**Safety Resources:**
- Women's Aid Tech Safety: https://www.womensaid.org.uk/information-support/what-is-domestic-abuse/tech-abuse/
- Refuge Tech Abuse: https://refuge.org.uk/
- Chayn safety guides: https://chayn.co/

---

## Importantcaveats

**What we CAN detect:**
- Most commercial stalkerware
- Network-based tracking
- Known C2 communications
- Typical beaconing patterns

**What we MIGHT MISS:**
- Custom/military-grade spyware
- Offline data collection (stored locally)
- New/unknown stalkerware variants
- Social engineering (abuser just asks)
- Physical tracking (AirTags found separately)

**Remember:** 
- No detection is 100% perfect
- Absence of indicators ≠ absence of stalkerware
- Trust the survivor's concerns
- Multiple detection methods increase confidence

**Most important:** Focus on safety, not perfect detection.