# Android device inspection checklist

**Print this and use during device analysis**

---

## Pre-Inspection

- [ ] Private room secured
- [ ] Client consent obtained verbally
- [ ] PiRogue WiFi password ready
- [ ] ADB tools prepared
- [ ] Evidence folder created for client

**Client Name:** _______________  

**Date:** _______________  

**Analyst:** _______________  

**Device Model:** _______________  

**Android Version:** _______________

---

## Phase 1: PiRogue Network Analysis (30 mins)

### Setup
- [ ] Client connected phone to PiRogue WiFi
- [ ] Started capture: `pirogue-intercept-gated start`
- [ ] Capture running for 10+ minutes

### During Capture - Have Client:
- [ ] Open messaging apps (WhatsApp, SMS, Signal)
- [ ] Check email
- [ ] Browse social media briefly
- [ ] Use any "suspicious" apps they've noticed
- [ ] Let phone sit idle for 2-3 minutes (check background activity)

### Review Dashboard Results:
- [ ] Any red flags shown?
- [ ] Unknown apps making connections?
- [ ] Regular beaconing patterns?
- [ ] Connections to known stalkerware domains?
- [ ] Unusual data uploads?

**Notes:**

_________________________________________

_________________________________________

_________________________________________


---

## Phase 2: Enable Developer Mode

### Instructions for Client:
1. Settings → About Phone (or About Device)
2. Find "Build Number"
3. Tap "Build Number" 7 times rapidly
4. Enter device PIN/password when prompted
5. "You are now a developer!" message should appear

- [ ] Developer Options enabled
- [ ] Settings → Developer Options → USB Debugging → ON
- [ ] Phone connected via USB
- [ ] "Allow USB debugging" prompt accepted on phone

---

## Phase 3: ADB Analysis

### Check ADB Connection
```bash
adb devices
# Should show device serial number
```
- [ ] ADB connected successfully

### List All Apps (Including Hidden)
```bash
adb shell pm list packages -3 | sort > apps_third_party.txt
adb shell pm list packages -s | sort > apps_system.txt
adb shell pm list packages -d | sort > apps_disabled.txt
```

- [ ] App lists exported
- [ ] Files saved to evidence folder

### Review Third-Party Apps
Look for suspicious names in `apps_third_party.txt`:

**Known stalkerware package patterns:**
- [ ] `com.android.systemupdate`
- [ ] `com.google.update` (if NOT from Google)
- [ ] `com.system.service`
- [ ] `com.android.settings.service`
- [ ] `com.security.update`
- [ ] `com.mobile.spy`
- [ ] Generic names: "Device Health", "System Update", "Wi-Fi Manager"

**Suspicious apps found:**

_________________________________________

_________________________________________


### Check Device Admin Apps
```bash
adb shell dumpsys device_policy | grep -A 5 "Admin Component"
```

**Device Admin apps:**
- [ ] List reviewed
- [ ] All apps recognised as legitimate?
- [ ] Unknown admin apps found?

**Unknown admin apps:**

_________________________________________

_________________________________________


### Check Accessibility Services
```bash
adb shell settings get secure enabled_accessibility_services
```

**Accessibility services enabled:**
- [ ] List reviewed
- [ ] TalkBack or legitimate services only?
- [ ] Unknown accessibility apps?

**Notes:**

_________________________________________

### Battery Stats (Identify Hidden Activity)
```bash
adb shell dumpsys batterystats --charged
```

Look for apps using battery when they shouldn't be:
- [ ] Battery stats reviewed
- [ ] Apps running in background unexpectedly?
- [ ] High battery drain from unknown apps?

**Suspicious activity:**

_________________________________________

### App Permissions Audit
```bash
# Check which apps have dangerous permissions
adb shell pm list permissions -d -g

# Check specific app permissions (replace PACKAGE_NAME)
adb shell dumpsys package PACKAGE_NAME | grep permission
```

**Apps with excessive permissions:**
- [ ] Location access (when shouldn't need it)
- [ ] SMS read/send (when shouldn't need it)
- [ ] Call logs access (when shouldn't need it)
- [ ] Camera/microphone (when shouldn't need it)
- [ ] Contacts access (when shouldn't need it)

**List apps with concerning permissions:**

_________________________________________

_________________________________________


---

## Phase 4: Manual Device Inspection

### Settings → Apps
- [ ] Settings → Apps → Show system apps
- [ ] Scroll through all apps looking for:
  - [ ] Unfamiliar names
  - [ ] Generic names ("System Service", "Update")
  - [ ] Apps with no icon
  - [ ] Duplicate apps (e.g., two "Calculator" apps)

**Suspicious apps found:**

_________________________________________

### Device Administrators
- [ ] Settings → Security → Device administrators (or Device admin apps)
- [ ] Review list of apps with admin access
- [ ] Recognise all of them?

**Unknown admin apps:**

_________________________________________

### Accessibility Services
- [ ] Settings → Accessibility → Installed services
- [ ] Review list of services
- [ ] TalkBack, Select to Speak are normal
- [ ] Unknown services using accessibility?

**Unknown accessibility services:**

_________________________________________

### Special App Access
- [ ] Settings → Apps → Special app access
- [ ] Battery optimisation → Apps NOT optimised (these run in background)
- [ ] Display over other apps → Apps allowed to overlay
- [ ] Usage access → Apps that can see usage stats

**Apps with unusual special access:**

_________________________________________

### Google Account Security
- [ ] Settings → Google → Manage Google Account → Security
- [ ] "Your devices" → Review all logged-in devices
- [ ] Unknown devices?
- [ ] Old devices that should be removed?

**Unknown devices:**

_________________________________________

### Location Settings
- [ ] Settings → Location → App location permissions
- [ ] Review which apps have location access
- [ ] "Allow all the time" should be MINIMAL (maps, emergency apps)
- [ ] Unexpected apps with location?

**Apps with unexpected location access:**

_________________________________________

### SMS Forwarding Rules
- [ ] Open Messages app → Settings
- [ ] Check for any forwarding rules
- [ ] Check for any unusual settings

- [ ] No forwarding found
- [ ] Forwarding found: _______________

### Recent Apps
- [ ] Press recent apps button (square or three lines)
- [ ] Look for unfamiliar apps that were running

**Unfamiliar recent apps:**

_________________________________________

---

## Phase 5: Photography Evidence

### Take Screenshots:
```bash
# Using ADB
adb exec-out screencap -p > screenshot_01_apps.png
```

- [ ] All installed apps screen
- [ ] Device administrators screen  
- [ ] Accessibility services screen
- [ ] Battery usage screen
- [ ] Google account devices
- [ ] Any suspicious app permissions
- [ ] Any suspicious app info screens

**Photos saved to evidence folder**

---

## Phase 6: Documentation

### Findings Summary

**Stalkerware Indicators Found:**
- [ ] Known stalkerware package names
- [ ] Unknown device admin apps
- [ ] Suspicious accessibility services
- [ ] Beaconing network behaviour (from PiRogue)
- [ ] Connections to stalkerware C2 servers
- [ ] Hidden/disabled apps
- [ ] Excessive permissions on unknown apps

**Confidence Level:**
- [ ] HIGH - Multiple indicators, known stalkerware domains
- [ ] MEDIUM - Suspicious apps/behaviour but not confirmed
- [ ] LOW - No clear indicators found
- [ ] NONE - Device appears clean

**Detailed Notes:**

_________________________________________

_________________________________________

_________________________________________

_________________________________________


### Evidence Collected:
- [ ] PiRogue capture files
- [ ] App lists (third-party, system, disabled)
- [ ] Screenshots of suspicious apps
- [ ] ADB command outputs
- [ ] Battery stats
- [ ] Device admin list

**Evidence Location:** `/opt/shelter-security/evidence/[client-name]/`

---

## Phase 7: Next Steps

Based on findings:

**If HIGH confidence stalkerware:**
- [ ] Follow EMERGENCY.md protocol
- [ ] Contact DV advocate immediately
- [ ] Do NOT remove yet if client at risk
- [ ] Preserve all evidence
- [ ] Schedule safety planning meeting

**If MEDIUM suspicion:**
- [ ] Research suspicious apps found
- [ ] Re-analyse with PiRogue over longer period
- [ ] Monitor for additional indicators
- [ ] Schedule follow-up in 1 week

**If LOW or NONE:**
- [ ] Explain findings to client
- [ ] Provide general security recommendations
- [ ] Offer re-check anytime
- [ ] Document that no indicators found

### Follow-Up Actions:

- [ ] Advocate contacted: _______________

- [ ] Safety plan needed: [ ] Yes [ ] No

- [ ] Follow-up scheduled: _______________

- [ ] Evidence backed up

- [ ] Client informed of findings (in appropriate way)


---

## Analyst signature

**I completed this analysis following shelter protocols and prioritising client safety.**

Analyst Name: _______________  

Signature: _______________  

Date: _______________  

Time: _______________

---

## Appendix: Common legitimate apps

**These are NORMAL and should NOT raise concern:**

- Google Play Services
- Google Play Store  
- Google Services Framework
- Samsung Knox (on Samsung devices)
- Find My Device (Google's official app)
- Family Link (if client uses it for kids)
- Any app client recognises and installed

**When in doubt:** Google the exact package name. Legitimate apps will have official documentation.