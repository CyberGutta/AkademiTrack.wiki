# AkademiTrack - GDPR Compliance Checklist 📋

**Last updated:** October 6, 2025  
**Status:** 🟡 Work in progress

---

## 🔴 PRIORITY 1 - FIX FIRST (Critical before release)

### 1. ✅ Privacy Policy Consent
- [x] Add checkbox on first startup: "I have read and accept the privacy policy"
- [x] Add link to privacy policy (open in browser or show in app)
- [x] Create fields in Supabase `user_profiles` table:
  - [x] `privacy_policy_accepted` (boolean)
  - [x] `privacy_policy_accepted_date` (timestamp)
  - [x] `privacy_policy_version` (string, e.g. "1.0")
- [x] Block app from starting if user hasn't accepted
- [x] Block website from starting if user hasn't accepted

### 2. 📄 Publish Privacy Policy on Website
- [x] Create new page: https://akademitrack.no/privacy (or GitHub Pages)
- [x] Publish privacy policy (both Norwegian and English)
- [ ] Add link in website footer
- [ ] Add link in app (open in browser)
- [ ] Add link on GitHub README
- [ ] Add "Last updated" date that updates automatically

### 3. 🗑️ Delete Local Data in App
- [ ] Add "Delete local data" button in Settings
- [ ] Implement deletion of:
  - [ ] Encrypted Feide login credentials
  - [ ] Cookies and tokens
  - [ ] App settings/preferences
  - [ ] Cache data
- [ ] Show confirmation dialog: "Are you sure? You'll need to log in again"
- [ ] Log out user automatically after deletion
- [ ] Add option: "Delete account completely" (local AND Supabase)

---

## 🟡 PRIORITY 2 - FIX MEDIUM (Important, but can wait)

### 4. 🔄 Privacy Policy Updates
- [ ] Define current version number in app (e.g. `CURRENT_PRIVACY_VERSION = "1.0"`)
- [ ] Implement version control on startup
- [ ] Show popup with "Privacy policy has been updated" when necessary
- [ ] Show changelog with changes
- [ ] Require new acceptance when policy is updated
- [ ] Update version number and date in database
- [ ] Implement notification system to all users when policy is updated

### 5. 🗂️ Data Export (Data Portability)
- [ ] Add "Export my data" button in Settings
- [ ] Collect data from:
  - [ ] All registration history from `stu_registrations`
  - [ ] Profile data from `user_profiles`
  - [ ] Leaderboard statistics
  - [ ] Timestamps for all activities
- [ ] Implement export as JSON or CSV file
- [ ] Let user choose storage location
- [ ] Show confirmation: "Your data has been exported to [path]"

### 6. ✏️ Edit All User Data
- [ ] Add "Edit profile" page in Settings
- [ ] Let users change/update Feide username
- [ ] Let users change/update Feide password
- [ ] Implement ability to change profile picture (if relevant)
- [ ] Implement ability to change display name (if relevant)
- [ ] Add "Report error" button for registration data

---

## 🟢 PRIORITY 3 - FIX LAST (Nice to have)

### 7. ⏸️ Pause Data Processing (Restriction)
**Simple version:**
- [ ] Add "Pause automatic registration" toggle in Settings
- [ ] Stop all automatic registration when paused
- [ ] Stop data fetching from iSkole.net when paused
- [ ] Show notice: "Automatic registration is paused"
- [ ] Save status in database: `data_processing_paused` (boolean)
- [ ] Let users reactivate anytime

### 8. 🗑️ Delete Data on Uninstallation
**Option 1 - "Prepare for uninstallation":**
- [ ] Add "Prepare for uninstallation" button
- [ ] Delete all local data on click
- [ ] Show message: "You can now safely uninstall the app"
- [ ] Add link to uninstallation instructions

**In the app:**
- [ ] Add message on first launch: "Remember to use 'Delete account' before uninstalling"

---

## 🌟 Extra Improvements (Optional)

- [ ] Create `/terms` page for terms of service
- [ ] Create `/contact` page for privacy inquiries
- [ ] Create changelog for privacy policy
- [ ] Implement admin panel to approve/correct registrations
- [ ] Implement inactivity check on server (6 months)
- [ ] Send email to inactive users: "Do you want to keep your account?"
- [ ] Automatic deletion after 30 days without response

---

## 📊 Progress Summary

| Priority | Category | Status | Completed |
|----------|----------|--------|-----------|
| 🔴 P1 | Consent + Privacy Policy Online + Delete Account | ⏳ | 0/3 features |
| 🟡 P2 | Data Export + Edit Data + Policy Updates | ⏳ | 0/3 features |
| 🟢 P3 | Pause Data + Uninstallation + Extra Features | ⏳ | 0/2+ features |

---

## 📝 Notes

_Add notes here while working on implementation..._

---

## 🔗 Relevant Links

- [GDPR Information](https://www.datatilsynet.no/)
- [Privacy Policy (when published)](https://akademitrack.no/privacy)
- [Supabase Documentation](https://supabase.com/docs)