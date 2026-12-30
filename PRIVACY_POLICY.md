# Dead Suite (Dead Tech) Privacy Policy

**Last updated:** December 29, 2026  
**Applies to:**
- **Dead Suite Hub** (`com.deadsuite.hub`)
- **Dead Vault** (`com.deadsuite.vault`)
- **Dead DNS** (`com.deadsuite.dns`)
- **Dead Sync** (`com.deadsuite.sync`)
- **Dead Notes** (`com.deadsuite.notes`)
- **Dead Auth** (`com.deadsuite.auth`)
- **Dead Link** (`com.deadsuite.link`)
- **Dead Shred** (`com.deadsuite.shred`)
- **Dead Pass** (`com.deadsuite.pass`)

## 1. Summary
All nine Dead Suite applications are **local-first privacy tools**. We do **not** run servers, analytics, crash-reporting SDKs, advertising SDKs, tracking pixels, or user accounts. We do **not** collect, store, sell, or share any personal data.

## 2. Per-App Network & Data Behavior

### Dead Suite Hub (`com.deadsuite.hub`)
- **Network access:** None (`INTERNET` permission is not requested).
- **Data stored:** Local app lock preferences only.
- **Cross-app communication:** Uses Android signature-level permissions (`com.deadsuite.permission.LOCK_ALL` and `com.deadsuite.permission.PANIC_WIPE`) so only Dead Suite apps signed with the same developer key can send or receive Lock All and Panic Wipe signals.

### Dead Vault (`com.deadsuite.vault`)
- **Network access:** None (`INTERNET` permission is not requested).
- **Data stored:** Files you explicitly import are encrypted on-device with AES-256-GCM using keys managed via the Android Keystore and stored only in app-private storage.
- **Exports & deletion:** Portable `.dvlt` backups are created only when you explicitly export them. Deleting an item or running Panic Wipe performs cryptographic shredding (destroying the per-item key) with zero log retention.

### Dead Notes (`com.deadsuite.notes`)
- **Network access:** None (`INTERNET` permission is not requested).
- **Data stored:** Notes you create are encrypted on-device with AES-256-GCM.
- **Exports & deletion:** `.dnotes` backups and `.md` exports are created only when you explicitly trigger them. Burn-After-Read notes and deleted notes are removed locally with zero log retention.

### Dead DNS (`com.deadsuite.dns`)
- **Installed app list (`QUERY_ALL_PACKAGES`):** Used strictly on-device to display installed user and system apps so you can select which apps to block or allow in the Split Tunneling firewall. Your installed app list is never transmitted off your device.
- **Local VPN (`VpnService`):** Used to run an on-device loopback firewall that blocks network traffic for apps you choose. Traffic is **not** routed through developer servers, inspected for advertising, monetized, or logged remotely.
- **Custom DNS (`INTERNET`):** If you configure a custom DNS resolver (such as Quad9, Cloudflare `1.1.1.1`, AdGuard, or your own IP), DNS queries are sent directly from your device to the DNS server you chose. The developer does not receive these queries.
- **Foreground service (`FOREGROUND_SERVICE_SPECIAL_USE`):** Keeps the user-enabled local loopback firewall active while running. Optional boot auto-start (`RECEIVE_BOOT_COMPLETED`) only restarts the firewall if you enable it in Settings.
- **Local logs:** Connection/firewall logs remain strictly on-device and can be restricted to RAM-only ephemeral mode.

### Dead Sync (`com.deadsuite.sync`)
- **Network access (`INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`):** Used strictly for direct peer-to-peer transfers over your local Wi-Fi / LAN using mDNS discovery (`_deadsync._tcp.`) and TCP sockets encrypted with `PBKDF2-HMAC-SHA256` and `AES-256-GCM`.
- **Cloud relay:** None. Transfers never leave your local network unless you explicitly connect to a peer outside it.
- **Inbox storage:** Received files remain in app-private storage until you export or shred them (manually or via the configurable Auto-Shred timer).

### Dead Auth (`com.deadsuite.auth`)
- **Network access:** None (`INTERNET` permission is not requested).
- **Data stored:** TOTP 2FA secrets you add are encrypted on-device with AES-256-GCM backed by the Android Keystore and stored only in app-private storage.
- **Exports & deletion:** Portable `.dauth` backups are created only when you explicitly export them. Deleting an entry or running Panic Wipe destroys local keys and secrets.

### Dead Link (`com.deadsuite.link`)
- **Network access:** None (`INTERNET` permission is not requested).
- **How it works:** Receives links via Android's share sheet (`ACTION_SEND`) or browser link handler (`ACTION_VIEW`), strips known tracking query parameters locally on-device, and optionally hands the cleaned URL back to another browser when you tap **Open**.
- **History:** Session cleaning history and counts remain in RAM only and are never written to disk or transmitted.

### Dead Shred (`com.deadsuite.shred`)
- **Network access:** None (`INTERNET` permission is not requested).
- **How it works:** Overwrites user-selected files locally (1-Pass Zeros, 1-Pass Random, or 3-Pass DoD + `fsync` + truncate + unlink). Pre-wipe SHA-256 receipts remain in RAM only.

### Dead Pass (`com.deadsuite.pass`)
- **Network access:** None (`INTERNET` permission is not requested).
- **Data stored:** Logins, notes, and recovery codes you save are encrypted on-device with AES-256-GCM backed by the Android Keystore and stored only in app-private storage.
- **Exports & deletion:** Portable `.dpass` backups are created only when you explicitly export them. Deleting an entry or running Panic Wipe destroys local keys and saved credentials.

## 3. Backups & Device Transfers
All nine apps set `android:allowBackup="false"` and declare Android 12+ `dataExtractionRules` that exclude app-private files, databases, preferences, and external app data from cloud backups and automated device-to-device transfers.

## 4. Biometrics
Biometric authentication (`USE_BIOMETRIC`) is handled entirely by Android's system `BiometricPrompt`. Dead Suite apps never receive, store, or transmit raw biometric data.

## 5. Third-Party Sharing
None. Because we do not collect data, there is no data to share with third parties.

## 6. Children's Privacy
Dead Suite apps do not knowingly collect personal information from anyone, including children under 13.

## 7. Changes to This Policy
If app behavior changes in a future release, this policy will be updated with a new effective date prior to publishing the update.

## 8. Bug Reports & Contact
All Dead Suite apps include an **optional, user-initiated "Report Bugs" feature** that prepares an email draft to `deadtelemetry@gmail.com` via your device's email app (keeping 7 of the 9 apps at zero `INTERNET` permission).
- Crash logs are stored locally only on your device and contain **only** app version, Android version, device model, timestamp, and stack trace — never file names, note text, PINs, keys, or browsing history.
- **Deletion pledge:** All submitted bug report information and crash logs are **securely destroyed once the bug fix is applied**.

- **Developer / Contact:** Dead Telemetry Technologies — `deadtelemetry@gmail.com`
