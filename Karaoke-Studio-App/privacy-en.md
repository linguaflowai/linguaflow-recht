---
layout: default
title: Privacy Policy – Karaoke Studio
---

# Privacy Policy for Karaoke Studio

**Last Updated:** December 2026

## 1. Core Principle: Local Processing Tool (No Own Servers)
The Android application **Karaoke Studio** is strictly a technical media processing tool for your own local audio and video files. We operate **no backend servers** and do not collect, store, track, or transmit any personal data, analytics, or media files to us.

## 2. Local Data Storage on Your Device
- **Media Files & Projects:** All imported audio or video files, locally generated instrumental tracks, LRC lyrics, and theme preferences remain exclusively in the local storage of your Android device.
- **API Keys (BYOK – Bring Your Own Key):** If you enter your own API keys for Google Gemini or Replicate, they are stored encrypted inside your device's secure keystore (`Expo SecureStore`) and are never shared with us or unauthorized third parties.

## 3. Optional Third-Party APIs (BYOK)
In **Instant Mode**, the app operates 100% offline on your device. Only when you explicitly trigger AI features using your own API key does the app establish a direct encrypted HTTPS connection from your device to the respective provider:
- **Google Gemini API (Google LLC / Google Ireland Limited):** To detect the song language and generate timestamped lyrics, a compressed audio track is sent directly to the Google Gemini API. Google's Privacy Policy applies: [https://google.com](https://google.com).
- **Replicate API (Replicate, Inc.):** If you choose the optional Studio Mode for cloud stem separation, the audio track is sent directly to Replicate. Replicate's Privacy Policy applies: [https://replicate.com](https://replicate.com).

## 4. App Permissions
- **Local Media / File Picker Access:** Used solely to read audio or video files explicitly selected by you and to export rendered karaoke videos.
- **Internet Access:** Used solely for optional BYOK API requests to Google Gemini or Replicate and for opening legal pages.

## 5. Your Rights & Data Deletion
Because all data resides locally on your device, you can delete stored API keys anytime inside the app settings and remove individual projects or all app data via your Android system settings.

## 6. Controller / Contact
Contact details can be found in the [Imprint / Legal Notice](imprint-en).
