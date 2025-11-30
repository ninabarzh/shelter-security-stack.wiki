# Emergency response protocol

**When stalkerware is confirmed on a client's device**

---

## CRITICAL SAFETY PRINCIPLES

### NEVER Remove Stalkerware Whilst Client Is At Risk

**Why:** Abuser will notice surveillance stopped. This can trigger:
- Escalated violence
- Panic/rage from abuser
- Loss of evidence before legal action
- Attempts to regain control

### ALWAYS Safety Plan First, Remove Second

The technology is secondary to the person's safety.

---

## Response checklist

### Phase 1: Immediate Assessment (DO THIS FIRST)

**Safety Questions:**
- [ ] Is client currently living with/near the abuser?
- [ ] Does abuser have keys to client's residence?
- [ ] Are there children involved?
- [ ] Does client have a safe place to go RIGHT NOW if needed?
- [ ] Has there been recent violence or threats?
- [ ] Does abuser have weapons?

**If client is in immediate danger:**
1. Call 999 or local emergency services
2. Activate shelter safety protocols
3. Technology intervention comes LATER

**Risk Assessment:**
- **High Risk:** Living with abuser, recent violence, no safe exit
  - **Action:** Do NOT touch the device. Focus on safety planning.
- **Medium Risk:** Separated but abuser has access, no recent violence
  - **Action:** Evidence preservation only. Wait for safety.
- **Low Risk:** Separated, safe location, restraining order in place
  - **Action:** Can proceed with removal after evidence collection.

### Phase 2: Coordination (REQUIRED)

**Contact these people BEFORE touching device:**

1. **Domestic Violence Advocate**
   - Brief on findings
   - Get safety assessment
   - Coordinate removal timing
   - Plan post-removal support

2. **Legal Advocate (if pursuing order of protection)**
   - Evidence may be needed for court
   - Get guidance on preservation
   - Understand jurisdiction laws

3. **Police (if filing report)**
   - Some jurisdictions treat stalkerware as crime
   - Evidence must be preserved properly
   - Get case number

**Document the coordination:**

Date: ___________

Advocate contacted: ___________

Safety plan status: [ ] In progress [ ] Complete

Safe removal date: ___________

Legal action planned: [ ] Yes [ ] No


### Phase 3: Evidence Preservation

**BEFORE removing anything, collect evidence:**
```bash
# 1. Export full PiRogue analysis
cd /opt/shelter-security/scripts
sudo ./export-evidence.sh client-name

# 2. Screenshot EVERYTHING on device
# Android:
adb exec-out screencap -p > screenshot_$(date +%Y%m%d_%H%M%S).png

# Or manually:
# - All installed apps
# - App permissions
# - Device admin apps
# - Accessibility services
# - Location settings
# - Google/Apple account devices
# - Any suspicious apps

# 3. Generate timestamped report
# (Included in export-evidence.sh)

# 4. Backup to external drive (TWO COPIES)
sudo ./backup.sh
# Store one copy at shelter, one with advocate

# 5. Chain of custody log
# (Automatically created by export-evidence.sh)
```

**Evidence must include:**
- [ ] PiRogue network captures (PCAP files)
- [ ] Screenshots of suspicious apps
- [ ] List of all installed packages
- [ ] Wazuh/Zeek alerts showing stalkerware connections
- [ ] Timestamps proving when surveillance occurred
- [ ] Photos of device (show it's client's phone)

**Legal note:** Some jurisdictions require specific evidence handling. Consult local legal advocate for requirements.

### Phase 4: Safety Planning

**Work with advocate to create plan:**

1. **Safe Location Confirmed**
   - Where will client go after removal?
   - When can they safely go there?
   - Who knows this location? (Trust circle only)

2. **Communication Plan**
   - New phone number? (Recommended)
   - Who gets new number? (Very selective)
   - Temporary burner phone until ready?

3. **Post-Removal Security**
   - Change ALL passwords (email, bank, social media)
   - Enable 2FA on all accounts (NOT SMS-based)
   - New email address for critical accounts
   - Remove from any shared family plans
   - Review all authorised devices on accounts

4. **If Staying at Shelter**
   - Shelter WiFi is safer than client's home network
   - Can do removal at shelter
   - Ongoing monitoring available

5. **Children's Devices**
   - Check any shared devices
   - Children's tablets/phones may also be monitored
   - Plan for checking those too

### Phase 5: Removal (ONLY AFTER ABOVE STEPS)

**Wait for confirmation:**
- [ ] Client is in safe location
- [ ] Advocate approves timing
- [ ] Evidence preserved
- [ ] New accounts/passwords ready

**Two removal options:**

#### Option A: Factory Reset (SAFEST)

**Why:** Guarantees complete removal of all stalkerware.

**Android:**

Before reset:

1. Backup photos/contacts to NEW Google account
2. Write down any needed info (contacts, etc.)
3. Remove SIM card (optional: get new number)

Reset process:

Settings → System → Reset → Factory data reset

After reset:

1. Set up with NEW Google account (never used before)
2. New password (unrelated to old ones)
3. Enable 2FA (authenticator app, NOT SMS)
4. Install apps from scratch (no restore from backup)
5. Review ALL app permissions
6. Disable location when not needed

**iOS:**

Before reset:

1. Backup photos to NEW iCloud account
2. Remove from any Family Sharing
3. Write down needed info

Reset process:
Settings → General → Transfer or Reset iPhone → Erase All Content and Settings

After reset:

1. Set up with NEW Apple ID (never used before)
2. New password
3. Enable 2FA (authenticator app)
4. Install apps from scratch
5. Review ALL app permissions
6. Disable Find My for privacy

#### Option B: Manual Removal (LESS SAFE)

**Only if:**
- Factory reset not possible (legal reasons, etc.)
- Client insists on keeping data
- Advocate approves this approach

**Process:**

```bash
# Android - via ADB
adb devices

# List all suspicious packages
adb shell pm list packages | grep -E "system.update|google.update|device.admin"

# For each suspicious package:
adb shell pm uninstall --user 0 com.suspicious.package

# Remove device admin access
adb shell dpm remove-active-admin com.suspicious.package/.AdminReceiver

# Clear app data for anything suspicious
adb shell pm clear com.suspicious.package

# Disable any unknown accessibility services
adb shell settings put secure enabled_accessibility_services ""

# Remove unknown VPN profiles
# (Must be done manually on device)
```

**iOS:**

Remove configuration profiles: 
Settings → General → VPN & Device Management → Remove each unknown profile

Remove Find My sharing: 
Settings → [Name] → Find My → Share My Location → OFF

Remove trusted devices: 
Settings → [Name] → Password & Security → Remove unknown devices

Check Screen Time: 
Settings → Screen Time → Ensure not monitored

Manual app removal: 
Long press suspicious apps → Remove App

### Phase 6: Post-Removal Security

**Immediately after removal:**

1. **Account Security Audit**

* [ ] Change email password (primary & recovery)
* [ ] Change all banking passwords
* [ ] Change social media passwords
* [ ] Change phone carrier account password
* [ ] Enable 2FA everywhere (authenticator app)
* [ ] Review all connected apps/services
* [ ] Revoke access to suspicious third-party apps

2. **Device Settings**

* [ ] Disable location services (except when needed)
* [ ] Review ALL app permissions
* [ ] Disable app installs from unknown sources (Android)
* [ ] Enable Find My Device lock (but understand abuser can't access)
* [ ] Set up screen lock with strong PIN/password
* [ ] Disable lock screen notifications (privacy)

**Communication Security**

* [ ] New phone number (if possible)
* [ ] Signal/WhatsApp for messaging (encrypted)
* [ ] Disappearing messages enabled
* [ ] Only share new number with trusted people
* [ ] Do NOT post on social media yet

**Ongoing Monitoring**

* [ ] Check PiRogue weekly for 1 month
* [ ] Review Google/Apple account devices weekly
* [ ] Monitor for unusual battery drain
* [ ] Watch for behaviour suggesting abuser has info
* [ ] Return to shelter if ANY concerns

### Phase 7: If Removal Fails or Stalkerware Returns

**Signs of reinfection:**
- Abuser knows things they shouldn't again
- Suspicious apps reappear
- PiRogue detects stalkerware domains again

**Response:**
1. **Client safety check** - Is she safe? Abuser have physical access again?
2. **How did it happen?**
   - Abuser got physical access to phone?
   - Phishing/social engineering?
   - "Find My Phone" still active?
3. **Factory reset** - No second chances this time
4. **Consider new device** - If financially possible
5. **Tighten security** - Screen lock, no leaving phone unattended

---

## Emergency Contacts Template

**Print this and keep with device:**

CLIENT EMERGENCY CONTACT INFO

Safe Contact Person: ________________

Phone: ________________

Address: ________________

Domestic Violence Advocate: ________________

Phone: ________________

24hr Hotline: 0808 2000 247 (UK)

Local Police (non-emergency): ________________

Case Number (if active): ________________

Legal Advocate: ________________

Phone: ________________

Shelter Contact: ________________

Phone: ________________

Safe Word (if client calls in danger): ________________


---

## If abuser becomes aware

**If abuser confronts client about stalkerware removal:**

1. **Immediate safety check** - Is client safe RIGHT NOW?
2. **Document threats** - Record/screenshot any messages
3. **Notify police** if threats of violence
4. **Activate safety plan** - Go to safe location
5. **Do NOT engage** - No explaining, defending, confronting
6. **Evidence secure** - Ensure all evidence backed up and safe

**If violence occurs or is threatened:**
- Call 999 immediately
- Activate shelter emergency protocols
- Document everything for restraining order

---

## Key Reminders

**The goal is not perfect evidence or complete removal.**

**The goal is keeping the person safe.**

- Safety planning is NOT optional
- Evidence is worthless if client gets hurt
- Trust client's assessment of their danger
- When in doubt, wait and coordinate
- Technology can be replaced. Lives cannot.

**You are not responsible for:**
- The abuser's actions
- Perfect technical solutions
- Immediate resolution

**You ARE responsible for:**
- Following safety protocols
- Coordinating with advocates
- Preserving evidence properly
- Respecting client's autonomy
- Prioritising safety over all else

---

**When stalkerware is found, take a breath. This is serious, but you have a protocol. Follow it. Coordinate with experts. Put safety first.**
