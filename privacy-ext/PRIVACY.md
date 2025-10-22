# Privacy Policy — StrongSD ERP Time Tracker Chrome Extension

_Last updated: October 2025_

## 1. Overview
The **StrongSD ERP Time Tracker** Chrome extension is developed and maintained by **StrongSD**.  
It connects to the StrongSD ERP system to help employees track working time directly from websites such as GitHub and Jira.

We respect your privacy and are committed to protecting your personal data.  
This document explains what information the extension collects, how it is used, and how it is stored.

---

## 2. Data We Collect
The extension collects and stores only the data necessary for its single purpose — tracking and syncing working time with the StrongSD ERP system.

Specifically, it may store the following information:
- **Authentication data:** access, refresh, and CSRF tokens used to authenticate the user with StrongSD ERP APIs.
- **User information:** user ID, name, and email retrieved from the ERP system after login.
- **Time tracking context:** project and task IDs, notes, and URLs related to time entries.
- **Website metadata:** limited information (e.g., issue titles and URLs) from GitHub and Jira to generate descriptive time entry notes.

No other personal, financial, or sensitive data is collected.

---

## 3. How We Use the Data
Collected data is used **only** to:
- Authenticate the user to StrongSD ERP.
- Create and update time entries in the ERP Time Tracker.
- Maintain active timer sessions.
- Improve user experience by remembering the last used project and task.

---

## 4. Data Storage and Security
All user data (tokens, settings, and project/task selections) is stored **locally** in the user's Chrome browser using `chrome.storage.local`.  
Data is **not shared** with third parties and is only transmitted securely over HTTPS to the StrongSD ERP and Time Tracker APIs.

StrongSD implements security measures to protect your data during transmission and storage.

---

## 5. Data Sharing
We **do not sell, rent, or share** user data with any third parties.  
All data exchanges occur strictly between your browser and StrongSD’s authorized backend services:
- `https://erp.strongsd.com`
- `https://erp-time-tracker.strongsd.com`

---

## 6. User Control
Users can:
- Log out at any time, which clears stored authentication tokens and user data.
- Remove the extension, which deletes all locally stored information.

---

## 7. Contact
If you have any questions about this Privacy Policy or your data, contact us at:

**StrongSD**  
📧 support@strongsd.com  
🌐 [https://strongsd.com](https://strongsd.com)

---

## 8. Changes to This Policy
We may update this Privacy Policy from time to time.  
Any changes will be reflected in this file, and the updated version will include a revised “Last updated” date.
