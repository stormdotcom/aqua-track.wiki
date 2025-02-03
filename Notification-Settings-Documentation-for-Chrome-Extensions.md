# AquaTrack Chrome Extension Notification Setting 


## Notification Settings Documentation

### Windows

#### Focus Assist / Do Not Disturb Settings

- **Windows 10:**
  - Open **Settings** → **System** → **Focus Assist**.
  - Ensure Focus Assist is set to **Off** or configured to allow notifications.
  
- **Windows 11:**
  - Open **Settings** → **System** → **Notifications** (or **Focus Assist** if available).
  - Confirm that Focus Assist is disabled, or that Chrome is allowed to display notifications.

#### Chrome Notification Permissions

- Open Chrome and navigate to:  
  **Settings** → **Privacy and security** → **Site Settings** → **Notifications**.
- Verify that notifications are enabled and that neither Chrome nor the AquaTrack extension is blocked.

---

### macOS

#### System Notification Settings

- Open **System Preferences**.
- Select **Notifications** (or **Notifications & Focus** on macOS Monterey and later).
- Locate **Google Chrome** in the list:
  - Ensure **Allow Notifications** is enabled.
  - Adjust banner, sound, and alert settings as needed.
- Check for any active **Do Not Disturb** or **Focus** modes that might suppress notifications.

#### Chrome Notification Permissions

- In Chrome, go to:  
  **Settings** → **Privacy and security** → **Site Settings** → **Notifications**.
- Confirm that notifications are enabled and not restricted for Chrome or the AquaTrack extension.

---

### Linux

> **Note:** Linux notification settings vary depending on your distribution and desktop environment.

#### GNOME (e.g., Ubuntu, Fedora)

- Open **Settings**.
- Navigate to **Notifications**.
- Ensure that notifications are enabled.
- Verify that Google Chrome is allowed to display notifications.
- Confirm that any **Do Not Disturb** mode is disabled.

#### KDE Plasma

- Open **System Settings**.
- Navigate to **Notifications**.
- Check that notifications are enabled for applications and, if configurable, specifically for Chrome.

#### Other Desktop Environments

- Consult your desktop environment’s documentation for managing notifications.
- Locate the centralized **Notifications** control panel or settings menu.
- Ensure that system-wide **Do Not Disturb** or quiet hours are not active.

#### Chrome Notification Permissions (Linux)

- In Chrome, access:  
  **Settings** → **Privacy and security** → **Site Settings** → **Notifications**.
- Verify that notifications are permitted for Chrome and that the AquaTrack extension isn’t blocked.

---

## Additional Considerations

- **Extension Permissions:**  
  Make sure that AquaTrack’s `manifest.json` includes the `"notifications"` permission.
  
- **Asset Verification:**  
  Confirm that any required assets (e.g., `icon.png`) are located in the correct directory and are valid.
  
- **Debugging:**  
  Utilize logging and callback functions in your code (e.g., in `chrome.notifications.create`) to capture and address any errors.  
  You can inspect the background service worker console via `chrome://extensions/` for further debugging details.

---

