# iOS device inspection checklist

**Print this and use during device analysis**

---

## Pre-inspection

- [ ] Private room secured
- [ ] Client consent obtained verbally
- [ ] PiRogue WiFi password ready
- [ ] Evidence folder created for client


**Client Name:** _______________

**Date:** _______________

**Analyst:** _______________

**Device Model:** _______________

**iOS Version:** _______________


---

## Phase 1: PiRogue network analysis (30 mins)

### Setup
- [ ] Client connected iPhone/iPad to PiRogue WiFi
- [ ] Started capture: `pirogue-intercept-gated start`
- [ ] Capture running for 10+ minutes

### During capture - have client:
- [ ] Open messaging apps (iMessage, WhatsApp, Signal)
- [ ] Check email
- [ ] Browse social media briefly
- [ ] Use any "suspicious" apps they've noticed
- [ ] Let phone sit idle for 2-3 minutes (check background activity)

### Review dashboard results:
- [ ] Any red flags shown?
- [ ] Unknown apps making connections?
- [ ] Regular beaconing patterns?
- [ ] Connections to known stalkerware domains?
- [ ] Unusual data uploads?
- [ ] Excessive Find My iPhone / iCloud activity?

**Notes:**

_________________________________________

_________________________________________

_________________________________________


---

## Phase 2: Apple account security

### Check logged-in devices
**Settings → [Name at top] → Scroll down to devices**

- [ ] List all devices shown
- [ ] Client recognises ALL devices?
- [ ] Any unknown devices logged in?
- [ ] Old devices that should be removed?

**Devices found:**

1. _______________

2. _______________

3. _______________

4. _______________


**Unknown devices:** _________________________________________


### Two-factor authentication

**Settings → [Name] → Sign-In & Security → Two-Factor Authentication**

- [ ] 2FA is enabled?
- [ ] Trusted phone numbers listed - all recognised?
- [ ] Unknown numbers receiving codes?

**Unknown trusted numbers:** _________________________________________

### Password & security

**Settings → [Name] → Password & Security**

- [ ] Review "Apps Using Apple ID"
- [ ] All apps recognised?
- [ ] Suspicious third-party apps with access?

**Unknown apps with Apple ID access:**

_________________________________________

---

## Phase 3: Location & tracking settings

### Find My
**Settings → [Name] → Find My**

- [ ] Find My iPhone: (ON/OFF) - Document current state
- [ ] Share My Location: **Is this ON?** ⚠️
  - [ ] If ON, who is it shared with?
  - [ ] Does client recognise all people?
- [ ] Family Sharing location visible to others?

**Location shared with:**

1. _______________

2. _______________

3. _______________


**Unknown people:** _________________________________________


**CRITICAL:** If "Share My Location" is ON and client doesn't recognise everyone, this is the tracking method.

### Location services

**Settings → Privacy & Security → Location Services**

- [ ] Review ALL apps with location access
- [ ] Note apps with "Always" access (background tracking)
- [ ] Unexpected apps with location?

**Apps with "Always" location access:**

1. _______________

2. _______________

3. _______________


**Unexpected location access:**
_________________________________________

### Significant locations

**Settings → Privacy & Security → Location Services → System Services → Significant Locations**

- [ ] Is this enabled?
- [ ] Review location history
- [ ] Does client know this exists?

**Note:** Apple stores this locally, but if Apple ID is compromised, abuser could access from their device.

---

## Phase 4: Screen time & family sharing

### Screen time

**Settings → Screen Time**

- [ ] Is Screen Time enabled?
- [ ] **Is it managed remotely?** ⚠️
  - [ ] Look for "This is your child's device" message
  - [ ] Look for restrictions client didn't set

**If remotely managed:**
- [ ] Who is the "parent" account?
- [ ] Does client recognise them?
- [ ] Did client set this up, or was it done to them?

**Remote management details:**
_________________________________________

### Family sharing

**Settings → [Name] → Family Sharing**

- [ ] Is client in a Family Sharing group?
- [ ] Who is the organiser?
- [ ] Who are the other members?
- [ ] Does client recognise everyone?
- [ ] What is being shared? (Purchases, Storage, Location?)

**Family members:**

1. _______________

2. _______________

3. _______________


**Unknown members:** _________________________________________


**CRITICAL:** Family Sharing can allow location tracking, purchase history visibility, and more. If abuser is organizer, they have significant control.

---

## Phase 5: Configuration profiles & MDM

### Check for profiles

**Settings → General → VPN & Device Management**

- [ ] Are there any profiles installed?
- [ ] **Configuration Profiles section exists?** ⚠️

**If profiles exist:**

**Profile Name:** _______________
- [ ] Client recognises this?
- [ ] When was it installed?
- [ ] Who installed it?

**Profile Name:** _______________
- [ ] Client recognises this?
- [ ] When was it installed?
- [ ] Who installed it?

**Unknown or suspicious profiles:** _________________________________________


**CRITICAL:** Configuration profiles can enable tracking, install apps, and control device remotely. Unknown profiles are HIGH PRIORITY indicators.

### Check for MDM (Mobile Device Management)

- [ ] Look for "Mobile Device Management" or "Remote Management"
- [ ] If present, device is being managed by organisation/individual
- [ ] Does client work for company that manages devices?

**If MDM found and not work-related:** MAJOR RED FLAG

---

## Phase 6: App inspection

### All Installed Apps
- [ ] Swipe through all home screens
- [ ] Open App Library (swipe left on home screens)
- [ ] Look for unfamiliar apps
- [ ] Look for apps trying to look like system apps

**Suspicious apps:**

_________________________________________


### App permissions
**Settings → Privacy & Security → (each category)**

Review each category:
- [ ] **Location Services** - Which apps have access?
- [ ] **Tracking** - Any apps allowed to track? (Should be OFF for all)
- [ ] **Contacts** - Unexpected apps?
- [ ] **Calendars** - Unexpected apps?
- [ ] **Photos** - Unexpected apps?
- [ ] **Microphone** - Unexpected apps?
- [ ] **Camera** - Unexpected apps?

**Apps with excessive permissions:**

_________________________________________

_________________________________________


### Focus/Do Not Disturb Sharing
**Settings → Focus**

- [ ] Review each Focus mode (Do Not Disturb, Sleep, etc.)
- [ ] Check "Share Focus Status" - Is it ON?
- [ ] If ON, others can see when client is using phone

**Focus status shared:** [ ] Yes [ ] No

---

## Phase 7: iCloud & backup settings

### iCloud Settings
**Settings → [Name] → iCloud**

- [ ] What is being synced to iCloud?
- [ ] Photos, Contacts, Messages, etc.?
- [ ] If Apple ID is compromised, all this data is accessible

**Synced to iCloud:**
- [ ] Photos
- [ ] Messages
- [ ] Contacts
- [ ] Calendars
- [ ] Notes
- [ ] Health
- [ ] Other: _______________

### iCloud Backup
- [ ] iCloud Backup enabled?
- [ ] When was last backup?
- [ ] Backup includes: Messages, Photos, Settings

**Note:** If abuser has Apple ID access, they can restore backup to their device and see everything.

---

## Phase 8: Messages & communication

### iMessage settings

**Settings → Messages**

- [ ] Text Message Forwarding enabled?
- [ ] If yes, which devices? All recognized?
- [ ] Unknown devices receiving texts?

**Devices receiving message forwards:**

_________________________________________

### Call forwarding
**Settings → Phone → Call Forwarding**

- [ ] Call forwarding enabled?
- [ ] If yes, what number?

**Forwarding to:** _________________________________________

### Mail Forwarding Rules
- [ ] Open Mail app
- [ ] Check each email account for forwarding rules
- [ ] Swipe on emails - any auto-archive rules?

**Forwarding found:** _________________________________________


---

## Phase 9: AirDrop & hand-off

### AirDrop
**Control Center → AirDrop**

- [ ] Current setting: (Everyone / Contacts Only / Off)
- [ ] Recommend: Contacts Only or Off

### Handoff
**Settings → General → AirPlay & Handoff**

- [ ] Hand-off enabled?
- [ ] Other devices can "continue" work from this iPhone
- [ ] All devices listed are recognised?

---

## Phase 10: Battery & data usage

### Battery Usage
**Settings → Battery**

- [ ] Review apps using battery
- [ ] Apps active in background unexpectedly?
- [ ] Unknown apps using significant battery?

**Suspicious battery usage:**

_________________________________________

### Cellular data

**Settings → Cellular (or Mobile Data)**

- [ ] Review data usage by app
- [ ] Apps using data in background unexpectedly?
- [ ] Unknown apps transferring data?

**Suspicious data usage:**
_________________________________________


---

## Phase 11: Photography Evidence

### Take Screenshots:
**Volume Up + Power button (iPhone X and later)**  
**Home + Power button (older iPhones)**

- [ ] All devices in Apple ID
- [ ] Find My location sharing settings
- [ ] Family Sharing members
- [ ] Configuration profiles (if any)
- [ ] Screen Time settings (if managed)
- [ ] Apps with excessive permissions
- [ ] Any suspicious app screens

**Photos saved to evidence folder**

---

## Phase 12: Documentation

### Findings summary

**Stalkerware/tracking indicators found:**
- [ ] Unknown devices in Apple ID
- [ ] Location sharing enabled to unrecognised person
- [ ] Configuration profiles installed
- [ ] MDM/remote management active
- [ ] Family Sharing with unrecognised members
- [ ] Screen Time managed remotely
- [ ] Message/call forwarding to unknown number
- [ ] Beaconing network behaviour (from PiRogue)
- [ ] Connections to stalkerware domains

**Confidence level:**
- [ ] HIGH - Multiple indicators, clear tracking methods
- [ ] MEDIUM - Suspicious settings but not confirmed
- [ ] LOW - No clear indicators found
- [ ] NONE - Device appears secure

**Tracking method identified:**
- [ ] Find My location sharing
- [ ] Family Sharing location tracking
- [ ] Configuration profile
- [ ] Compromised Apple ID (logged in on abuser's device)
- [ ] Stalkerware app installed
- [ ] Screen Time parental controls
- [ ] Message forwarding

**Detailed Notes:**

_________________________________________

_________________________________________

_________________________________________

_________________________________________

### Evidence collected:

- [ ] PiRogue capture files
- [ ] Screenshots of suspicious settings
- [ ] List of Apple ID devices
- [ ] Configuration profile details (if any)
- [ ] Network connection logs

**Evidence Location:** `/opt/shelter-security/evidence/[client-name]/`

---

## Phase 13: Next steps

Based on findings:

**If HIGH confidence tracking:**

- [ ] Follow [emergency protocol](emergency.md)
- [ ] Contact DV advocate immediately
- [ ] Do NOT change settings yet if client at risk
- [ ] Preserve all evidence
- [ ] Schedule safety planning meeting

**Specific tracking methods to address:**

- [ ] Remove from Family Sharing
- [ ] Disable location sharing
- [ ] Change Apple ID password (after safety plan)
- [ ] Remove configuration profiles
- [ ] Remove unknown devices from Apple ID

**If MEDIUM suspicion:**

- [ ] Re-analyse with PiRogue over longer period
- [ ] Monitor for additional indicators
- [ ] Educate client on suspicious settings
- [ ] Schedule follow-up in 1 week

**If LOW or NONE:**
- [ ] Explain findings to client
- [ ] Provide general security recommendations
- [ ] Recommend enabling 2FA (if not already)
- [ ] Offer re-check anytime

### Follow-Up Actions:
- [ ] Advocate contacted: _______________
- [ ] Safety plan needed: [ ] Yes [ ] No
- [ ] Follow-up scheduled: _______________
- [ ] Evidence backed up
- [ ] Client informed of findings (in appropriate way)

---

## Analyst Signature

**I completed this analysis following shelter protocols and prioritising client safety.**

Analyst Name: _______________  

Signature: _______________  

Date: _______________  

Time: _______________


---

## Appendix: Common Legitimate Apple Services

**These are NORMAL and should NOT raise concern:**

- Find My iPhone (if client enabled it themselves)
- Family Sharing (if client knows all members)
- Screen Time (if client set it up for themselves)
- iCloud sync of Photos, Messages, etc.
- Hand-off between client's own devices
- Apple Pay
- Apple Watch connection

**When in doubt:** Ask client "Did you set this up?" and "Do you know why this is here?"

---

## iOS-Specific Red Flags

**Highest Priority Indicators:**

1. **Configuration Profiles** - Should almost never be present on personal devices
2. **Unknown Family Sharing Organiser** - Gives significant control
3. **Screen Time Managed Remotely** - "Parent" has full visibility and control
4. **Location Shared with Unknown Person** - Direct tracking
5. **Unknown Devices in Apple ID** - All data accessible from those devices

**iOS makes traditional stalkerware apps difficult, so abusers use Apple's own features instead.**
