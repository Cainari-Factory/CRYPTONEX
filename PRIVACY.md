# Privacy Policy — CRYPTONEX

**Effective Date:** December 14, 2026  
**Developer:** Constantin Istratii (Cainari Factory)  
**App Package:** `com.istratii.cryptonex`  
**Contact / Support:** [GitHub Issues](https://github.com/Cainari-Factory/CRYPTONEX/issues)

---

## 1. Overview
**CRYPTONEX** is a 100% offline password generator, username generator, and local encrypted vault for Android. The app is designed so that all generation and storage happen exclusively on your device.

## 2. Data Collection & Network Access
* **No Internet Permission:** CRYPTONEX does not request `INTERNET` permission and cannot send or receive data over the network.
* **No Data Collection:** We do not collect, transmit, sell, or share any personal data, passwords, PINs, usernames, usage analytics, crash logs, or advertising identifiers.
* **No Third-Party SDKs or Ads:** The app contains no advertising networks, analytics trackers, or cloud sync services.

## 3. Local Storage & Encryption
* **Encrypted Vault:** Entries saved in the Vault are encrypted locally on your device using **Android Keystore** (`AES/GCM/NoPadding`) and stored in a private local **Room** database (`allowBackup="false"`).
* **Biometric Access:** `BiometricPrompt` is handled solely by the Android operating system; CRYPTONEX never accesses or stores your biometric data.
* **Clipboard Protection:** On Android 13+, copied passwords and PINs are marked with `ClipDescription.EXTRA_IS_SENSITIVE` and automatically cleared from the clipboard after 45 seconds.
* **User-Initiated Export:** If you choose to export a backup file, it is saved only to the location you explicitly select via the Android system file picker.

## 4. Children's Privacy
CRYPTONEX does not collect any personal information from anyone, including children under 13.

## 5. Changes to This Policy
Any updates to this Privacy Policy will be published in the official repository:  
https://github.com/Cainari-Factory/CRYPTONEX/blob/main/PRIVACY.md
