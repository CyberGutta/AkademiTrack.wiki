<html>
<body>
<!--StartFragment--><html><head></head><body><h1>AkademiTrack - GDPR Compliance Checklist 📋</h1>
<p><strong>Last updated:</strong> October 6, 2025<br>
<strong>Status:</strong> 🟡 Work in progress</p>
<hr>
<h2>🔴 PRIORITY 1 - FIX FIRST (Critical before release)</h2>
<h3>1. ✅ Privacy Policy Consent</h3>
<ul>
<li>[ ] Add checkbox on first startup: "I have read and accept the privacy policy"</li>
<li>[ ] Add link to privacy policy (open in browser or show in app)</li>
<li>[ ] Create fields in Supabase <code>user_profiles</code> table:
<ul>
<li>[ ] <code>privacy_policy_accepted</code> (boolean)</li>
<li>[ ] <code>privacy_policy_accepted_date</code> (timestamp)</li>
<li>[ ] <code>privacy_policy_version</code> (string, e.g. "1.0")</li>
</ul>
</li>
<li>[ ] Block app from starting if user hasn't accepted</li>
</ul>
<h3>2. 📄 Publish Privacy Policy on Website</h3>
<ul>
<li>[ ] Create new page: https://akademitrack.no/privacy (or GitHub Pages)</li>
<li>[ ] Publish privacy policy (both Norwegian and English)</li>
<li>[ ] Add link in website footer</li>
<li>[ ] Add link in app (open in browser)</li>
<li>[ ] Add link on GitHub README</li>
<li>[ ] Add "Last updated" date that updates automatically</li>
</ul>
<h3>3. 🗑️ Delete Local Data in App</h3>
<ul>
<li>[ ] Add "Delete local data" button in Settings</li>
<li>[ ] Implement deletion of:
<ul>
<li>[ ] Encrypted Feide login credentials</li>
<li>[ ] Cookies and tokens</li>
<li>[ ] App settings/preferences</li>
<li>[ ] Cache data</li>
</ul>
</li>
<li>[ ] Show confirmation dialog: "Are you sure? You'll need to log in again"</li>
<li>[ ] Log out user automatically after deletion</li>
<li>[ ] Add option: "Delete account completely" (local AND Supabase)</li>
</ul>
<hr>
<h2>🟡 PRIORITY 2 - FIX MEDIUM (Important, but can wait)</h2>
<h3>4. 🔄 Privacy Policy Updates</h3>
<ul>
<li>[ ] Define current version number in app (e.g. <code>CURRENT_PRIVACY_VERSION = "1.0"</code>)</li>
<li>[ ] Implement version control on startup</li>
<li>[ ] Show popup with "Privacy policy has been updated" when necessary</li>
<li>[ ] Show changelog with changes</li>
<li>[ ] Require new acceptance when policy is updated</li>
<li>[ ] Update version number and date in database</li>
<li>[ ] Implement notification system to all users when policy is updated</li>
</ul>
<h3>5. 🗂️ Data Export (Data Portability)</h3>
<ul>
<li>[ ] Add "Export my data" button in Settings</li>
<li>[ ] Collect data from:
<ul>
<li>[ ] All registration history from <code>stu_registrations</code></li>
<li>[ ] Profile data from <code>user_profiles</code></li>
<li>[ ] Leaderboard statistics</li>
<li>[ ] Timestamps for all activities</li>
</ul>
</li>
<li>[ ] Implement export as JSON or CSV file</li>
<li>[ ] Let user choose storage location</li>
<li>[ ] Show confirmation: "Your data has been exported to [path]"</li>
</ul>
<h3>6. ✏️ Edit All User Data</h3>
<ul>
<li>[ ] Add "Edit profile" page in Settings</li>
<li>[ ] Let users change/update Feide username</li>
<li>[ ] Let users change/update Feide password</li>
<li>[ ] Implement ability to change profile picture (if relevant)</li>
<li>[ ] Implement ability to change display name (if relevant)</li>
<li>[ ] Add "Report error" button for registration data</li>
</ul>
<hr>
<h2>🟢 PRIORITY 3 - FIX LAST (Nice to have)</h2>
<h3>7. ⏸️ Pause Data Processing (Restriction)</h3>
<p><strong>Simple version:</strong></p>
<ul>
<li>[ ] Add "Pause automatic registration" toggle in Settings</li>
<li>[ ] Stop all automatic registration when paused</li>
<li>[ ] Stop data fetching from iSkole.net when paused</li>
<li>[ ] Show notice: "Automatic registration is paused"</li>
<li>[ ] Save status in database: <code>data_processing_paused</code> (boolean)</li>
<li>[ ] Let users reactivate anytime</li>
</ul>
<h3>8. 🗑️ Delete Data on Uninstallation</h3>
<p><strong>Option 1 - "Prepare for uninstallation":</strong></p>
<ul>
<li>[ ] Add "Prepare for uninstallation" button</li>
<li>[ ] Delete all local data on click</li>
<li>[ ] Show message: "You can now safely uninstall the app"</li>
<li>[ ] Add link to uninstallation instructions</li>
</ul>
<p><strong>In the app:</strong></p>
<ul>
<li>[ ] Add message on first launch: "Remember to use 'Delete account' before uninstalling"</li>
</ul>
<hr>
<h2>🌟 Extra Improvements (Optional)</h2>
<ul>
<li>[ ] Create <code>/terms</code> page for terms of service</li>
<li>[ ] Create <code>/contact</code> page for privacy inquiries</li>
<li>[ ] Create changelog for privacy policy</li>
<li>[ ] Implement admin panel to approve/correct registrations</li>
<li>[ ] Implement inactivity check on server (6 months)</li>
<li>[ ] Send email to inactive users: "Do you want to keep your account?"</li>
<li>[ ] Automatic deletion after 30 days without response</li>
</ul>
<hr>
<h2>📊 Progress Summary</h2>

Priority | Category | Status | Completed
-- | -- | -- | --
🔴 P1 | Consent + Privacy Policy Online + Delete Account | ⏳ | 0/3 features
🟡 P2 | Data Export + Edit Data + Policy Updates | ⏳ | 0/3 features
🟢 P3 | Pause Data + Uninstallation + Extra Features | ⏳ | 0/2+ features


<hr>
<h2>📝 Notes</h2>
<p><em>Add notes here while working on implementation...</em></p>
<hr>
<h2>🔗 Relevant Links</h2>
<ul>
<li><a href="https://www.datatilsynet.no/">GDPR Information</a></li>
<li><a href="https://akademitrack.no/privacy">Privacy Policy (when published)</a></li>
<li><a href="https://supabase.com/docs">Supabase Documentation</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># AkademiTrack - GDPR Compliance Checklist 📋

**Last updated:** October 6, 2025  
**Status:** 🟡 Work in progress

---

## 🔴 PRIORITY 1 - FIX FIRST (Critical before release)

### 1. ✅ Privacy Policy Consent
- [ ] Add checkbox on first startup: "I have read and accept the privacy policy"
- [ ] Add link to privacy policy (open in browser or show in app)
- [ ] Create fields in Supabase `user_profiles` table:
  - [ ] `privacy_policy_accepted` (boolean)
  - [ ] `privacy_policy_accepted_date` (timestamp)
  - [ ] `privacy_policy_version` (string, e.g. "1.0")
- [ ] Block app from starting if user hasn't accepted

### 2. 📄 Publish Privacy Policy on Website
- [ ] Create new page: https://akademitrack.no/privacy (or GitHub Pages)
- [ ] Publish privacy policy (both Norwegian and English)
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

- [[GDPR Information](https://www.datatilsynet.no/)](https://www.datatilsynet.no/)
- [[Privacy Policy (when published)](https://akademitrack.no/privacy)](https://akademitrack.no/privacy)
- [[Supabase Documentation](https://supabase.com/docs)](https://supabase.com/docs)