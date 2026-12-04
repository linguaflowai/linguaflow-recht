---
layout: default
title: Datenschutzerklärung – Karaoke Studio
---

# Datenschutzerklärung für Karaoke Studio

**Stand:** Dezember 2026

## 1. Grundprinzip: Lokales Bearbeitungswerkzeug (Kein eigener Server)
Die Android-App **Karaoke Studio** ist ein reines technisches Bearbeitungswerkzeug für deine eigenen, lokal auf dem Gerät gespeicherten Audio- und Videodateien. Wir betreiben **keine eigenen Backend-Server** und erheben, speichern oder übertragen keinerlei personenbezogene Daten, Nutzungsstatistiken oder Mediendateien an uns.

## 2. Lokale Datenspeicherung auf deinem Gerät
- **Mediendateien & Projekte:** Alle importierten Musik- oder Videodateien, erzeugten Instrumentalspuren, LRC-Songtexte sowie Design-Einstellungen verbleiben ausschließlich im lokalen App-Speicher deines Android-Geräts.
- **API-Schlüssel (BYOK – Bring Your Own Key):** Wenn du eigene API-Keys für Google Gemini oder Replicate hinterlegst, werden diese verschlüsselt im lokalen Android Keystore (`Expo SecureStore`) gespeichert und niemals an Dritte oder an uns weitergegeben.

## 3. Optionale Nutzung von Drittanbieter-APIs (BYOK)
Die App funktioniert im **Sofort-Modus** vollständig offline auf deinem Gerät. Nur wenn du aktiv KI-Funktionen mit deinem eigenen API-Key startest, baut die App direkt von deinem Gerät eine verschlüsselte HTTPS-Verbindung zu dem jeweiligen Dienst auf:
- **Google Gemini API (Google Ireland Limited / Google LLC):** Zur automatischen Spracherkennung und Generierung zeitgestempelter Songtexte wird eine komprimierte Audiospur direkt an die Google Gemini API gesendet. Es gelten die Datenschutzbestimmungen von Google: [https://google.com](https://google.com).
- **Replicate API (Replicate, Inc.):** Wenn du den optionalen Studio-Modus für Cloud-Stem-Separation aktivierst, wird die Audiospur direkt an Replicate übertragen. Es gelten die Datenschutzbestimmungen von Replicate: [https://replicate.com](https://replicate.com).

## 4. Berechtigungen der App
- **Zugriff auf lokale Medien (Speicher / Dateiauswahl):** Wird ausschließlich verwendet, um von dir aktiv ausgewählte Audio- oder Videodateien zu laden und exportierte Karaoke-Videos bereitzustellen.
- **Internetzugriff:** Wird ausschließlich für optionale API-Anfragen an Google Gemini / Replicate (mit deinem eigenen Key) sowie zum Öffnen der rechtlichen Hinweise genutzt.

## 5. Deine Rechte & Datenlöschung
Da alle Daten ausschließlich lokal auf deinem Gerät gespeichert sind, kannst du gespeicherte API-Keys jederzeit in den App-Einstellungen löschen sowie einzelne Projekte oder alle App-Daten über die Android-Systemeinstellungen vollständig entfernen.

## 6. Verantwortlicher
Angaben zum Verantwortlichen findest du im [Impressum](imprint-de).
