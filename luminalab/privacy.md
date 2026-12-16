# Privacy Policy for LuminaLab

**Last updated:** December 2026

## 1. Controller
[First and Last Name / Business Name]  
[Street and House Number]  
[Postal Code City], Germany  
Email: [Contact Email Address]

## 2. Core Principle: Local Processing Without Our Own Servers
**LuminaLab** is a local media and project management application. We do **not** operate our own servers, do not create user accounts, and do not collect analytics, tracking, or advertising data. All imported or captured photos, videos, ratings, color tags, keywords, descriptions, and edits are stored exclusively locally inside the protected application storage of your device.

## 3. Data and Device Permissions Processed Locally
Depending on the features you actively use, the app accesses the following data and device functions:

* **Media Libraries (Photos & Videos):** When importing from your device gallery or via the system share sheet, selected files are copied locally into the app's private storage. Your original files remain unchanged.
* **Camera and Microphone:** When you use the built-in camera feature, photos or videos (including audio) are captured and saved directly to local app storage.
* **Location Data (GPS) and Place Lookup:**
  * If the app reads existing GPS coordinates from your media metadata (EXIF/MP4) or captures your current device location during a direct camera capture (after your permission), those coordinates are stored locally.
  * To display place names (such as a city), the app passes the coordinates to your operating system's built-in geocoding service (Android Geocoder / Google Location Services).
* **Device Lock / Biometrics:** To unlock the hidden media section, the app uses your operating system's native authentication (fingerprint, face recognition, PIN, or pattern). Biometric data is processed solely by the operating system and is never accessible to LuminaLab.

## 4. Optional AI Image Analysis (Bring Your Own Key)
LuminaLab offers an optional AI image analysis feature to automatically generate descriptions and keywords:

* **Storage of Your API Keys:** If you enter your own API key for **Google Gemini** or **Groq**, it is stored exclusively in encrypted form inside your device's hardware-backed secure storage (**Android Keystore** or **Apple Keychain**) and is never transmitted to us.
* **Data Transmission Upon Active Use:** Only when you actively tap **"Analyze with AI"** in the media viewer is the respective image—together with the selected target language—sent directly from your device via an encrypted HTTPS connection to the provider you configured:
  * **Google Gemini API** (Google Ireland Limited / Google LLC) – Privacy Policy: https://google.com
  * **Groq API** (Groq, Inc.) – Privacy Policy: https://groq.com
* Without actively triggering the AI analysis, no communication with AI providers takes place.

## 5. Optional Google Photos Integration
If you use the optional Google Photos picker, authentication takes place directly via Google OAuth (Google Ireland Limited / Google LLC). LuminaLab only receives access to the specific items you actively select in the Google Photos Picker and downloads them locally to your device. OAuth tokens are stored exclusively in encrypted form in your device's secure storage.

## 6. Opening External Map Applications
When you tap the location preview card in the media viewer or card view, the app opens your installed maps application (such as Google Maps) via a standard `geo:` link and passes the stored coordinates.

## 7. Retention and Deletion
All locally stored media, metadata, and API keys remain on your device until you delete them within the app, remove individual API keys, or uninstall the app completely.

## 8. Your Rights Under the GDPR
Because we do not store personal data on our own servers, your data remains entirely under your own control on your device. To the extent we process personal data in individual cases (for example, when you contact us by email), you have the right of access (Art. 15 GDPR), rectification (Art. 16 GDPR), erasure (Art. 17 GDPR), restriction of processing (Art. 18 GDPR), data portability (Art. 20 GDPR), and the right to lodge a complaint with a supervisory authority (Art. 77 GDPR).
