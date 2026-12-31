---
title: Privacy Policy for Slipcase
---

**Last Updated: December 31, 2026**

## Overview

Slipcase (formerly Turnr, "the App") is a native iOS client for Hardcover.app that helps you track your reading progress. This Privacy Policy explains how the App handles your information.

## Information We Collect

### Hardcover Sign-In Credentials
- The App uses Hardcover OAuth to connect your account
- OAuth access and refresh tokens are stored **locally on your device only** using iOS Keychain
- Existing users may continue to use a personal Hardcover API key; it is also stored in Keychain
- Credentials are transmitted only to Hardcover's official authorization and API services

### No Personal Data Collection
We do not collect, store, or transmit any of the following:
- Personal identification information
- Usage analytics or tracking data
- Crash reports or diagnostics
- Device information
- Location data
- Cookies or similar tracking technologies

## How We Use Information

### API Communication
- The App uses your OAuth access token or legacy API key to communicate directly with Hardcover's API (api.hardcover.app)
- All reading data (books, progress, lists, etc.) is retrieved from and stored on Hardcover's servers
- We act solely as a client interface to Hardcover's service

### Camera & On-Device Cover Processing
- Slipcase uses the camera only when you choose to scan a book barcode (ISBN) or photograph a book cover to identify a title (Cover Match)
- Barcode scanning and cover text recognition run **on your device** using Apple frameworks (VisionKit / Vision); photos are not uploaded to the developer's servers
- If you enable optional on-device Apple Intelligence assistance for Cover Match, processing remains on your device

### Local Release Notifications
- If you opt in to release notifications, Slipcase schedules local notifications on your device for upcoming books in your library
- Notification preferences and schedules are stored locally; you can disable them at any time in Slipcase or iOS Settings

### Local Storage & Private iCloud Sync
- Book cover images are temporarily cached on your device for performance
- User preferences (sort orders, reading progress modes, appearance, and notification preferences) are stored locally using iOS UserDefaults
- Widget data is stored in a shared App Group for widget functionality
- If you are signed into iCloud on your device, completed reading sessions, daily reading activity, reading deadlines, and synced reading preferences are stored in your **private Apple iCloud (CloudKit) database** so they persist across reinstalls and sync across your devices. Active session timers, Hardcover credentials, and notification permissions remain device-local.
- Slipcase's developer cannot access data stored in your private iCloud database.

## Third-Party Services

### Hardcover.app & Apple iCloud
The App communicates with Hardcover.app's API and, when iCloud is enabled on your device, Apple's private CloudKit service. Please review Hardcover's privacy policy at [hardcover.app](https://hardcover.app) and Apple's privacy policy at [apple.com/privacy](https://www.apple.com/privacy) for information about how they handle your data.

## Data Retention

- Reading data is stored on Hardcover's servers; local caches and preferences are stored on your device; completed reading activity, deadlines, and synced preferences are also stored in your private iCloud database when iCloud is enabled
- Disconnecting Hardcover revokes the OAuth refresh token when possible and removes local credentials; your reading activity stays saved on your device and in your private iCloud database for that Hardcover account
- Disconnecting before deletion removes Keychain credentials; iOS may otherwise retain Keychain items for a later reinstall
- Deleting the App removes its caches and ordinary local app data; you can manage or delete Slipcase's iCloud data in iOS Settings → [Your Name] → iCloud
- To delete your Hardcover reading data, you must do so through your Hardcover account

## Children's Privacy

The App does not knowingly collect information from children under 13. If you are under 13, please do not use this App without parental consent.

## Your Rights

You have the right to:
- Delete all local data by uninstalling the App
- Disconnect the Hardcover session in Slipcase or revoke access through your Hardcover account
- Request information about data stored by Hardcover through their service

## Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted on this page with an updated "Last Updated" date.

## Data Security

- OAuth tokens and legacy API keys are stored using iOS Keychain
- All communication with Hardcover uses HTTPS encryption
- No data is shared with third parties other than Hardcover and Apple iCloud (private database only)

## International Users

The App can be used worldwide. Data is processed by Hardcover according to their privacy policy and terms of service.

## Contact

For questions about this Privacy Policy or the App:
- Support & issues: [daniemi90.github.io/slipcase-support](https://daniemi90.github.io/slipcase-support/)
- Open an issue on [github.com/daniemi90/slipcase-support](https://github.com/daniemi90/slipcase-support)

For questions about your reading data and account:
- Contact Hardcover directly through their website

## Consent

By using Slipcase, you consent to this Privacy Policy and agree to its terms.

---

**Note:** This app is an independent client for Hardcover.app and is not officially affiliated with or endorsed by Hardcover.

**Acknowledgments:** Slipcase began as a fork of [Softcover](https://github.com/komadorirobin/Softcover) by Robin Bolinsson and has since grown into an independent client. Thank you to Robin Bolinsson for his original work.
