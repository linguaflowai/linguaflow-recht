# Datenschutzerklärung für LuminaLab

**Stand:** Dezember 2026

## 1. Verantwortlicher
[Vor- und Nachname / Unternehmensbezeichnung]  
[Straße und Hausnummer]  
[PLZ Ort], Deutschland  
E-Mail: [Kontakt-E-Mail-Adresse]

## 2. Grundprinzip: Lokale Datenverarbeitung ohne eigene Server
**LuminaLab** ist eine lokale Medien- und Projektverwaltungs-App. Wir betreiben **keine eigenen Server**, legen keine Nutzerkonten an und erheben weder Analyse-, Tracking- noch Werbedaten. Sämtliche von Ihnen importierten oder aufgenommenen Fotos, Videos, Bewertungen, Farb-Tags, Schlagwörter, Beschreibungen und Bearbeitungen werden ausschließlich lokal im geschützten Anwendungsspeicher Ihres Endgeräts gespeichert.

## 3. Verarbeitete Daten und Berechtigungen auf Ihrem Gerät
Je nachdem, welche Funktionen Sie aktiv nutzen, greift die App auf folgende Daten und Gerätefunktionen zu:

* **Medienbibliotheken (Fotos & Videos):** Beim Import aus der Geräte-Galerie oder über die System-Teilen-Funktion werden ausgewählte Dateien lokal in den privaten App-Speicher kopiert. Ihre Originaldateien bleiben unverändert.
* **Kamera und Mikrofon:** Wenn Sie die integrierte Kamera-Funktion nutzen, werden Fotos oder Videos (mit Ton) aufgenommen und direkt im lokalen App-Speicher abgelegt.
* **Standortdaten (GPS) und Ortsauflösung:**
  * Liest die App vorhandene GPS-Koordinaten aus den Metadaten (EXIF/MP4) Ihrer Medien aus oder erfasst bei einer direkten Kamera-Aufnahme (nach Ihrer Freigabe) den aktuellen Gerätestandort, werden diese Koordinaten lokal gespeichert.
  * Zur Anzeige von Ortsnamen (z. B. Stadt) übergibt die App die Koordinaten an den integrierten Geocoding-Dienst Ihres Betriebssystems (Android Geocoder / Google-Standortdienste).
* **Gerätesperre / Biometrie:** Zum Öffnen des ausgeblendeten Medienbereichs nutzt die App die betriebssystemeigene Authentifizierung (Fingerabdruck, Gesichtserkennung, PIN oder Muster). Biometrische Daten werden ausschließlich durch das Betriebssystem verarbeitet und sind für LuminaLab nicht einsehbar.

## 4. Optionale KI-Bildanalyse (Bring Your Own Key)
LuminaLab bietet eine optionale KI-Bildanalyse zur automatischen Erstellung von Bildbeschreibungen und Schlagwörtern:

* **Speicherung Ihrer API-Schlüssel:** Wenn Sie einen eigenen API-Schlüssel für **Google Gemini** oder **Groq** hinterlegen, wird dieser ausschließlich verschlüsselt im hardwaregestützten Sicherheitsspeicher Ihres Geräts (**Android Keystore** bzw. **Apple Keychain**) gespeichert und niemals an uns übertragen.
* **Datenübermittlung bei aktiver Nutzung:** Erst wenn Sie im Bildbetrachter aktiv auf **„Mit KI analysieren“** tippen, wird das jeweilige Bild zusammen mit der gewählten Zielsprache direkt von Ihrem Gerät über eine verschlüsselte HTTPS-Verbindung an den von Ihnen konfigurierten Anbieter übermittelt:
  * **Google Gemini API** (Google Ireland Limited / Google LLC) – Datenschutzerklärung: https://google.com
  * **Groq API** (Groq, Inc.) – Datenschutzerklärung: https://groq.com
* Ohne Ihr aktives Auslösen der KI-Analyse findet keinerlei Kommunikation mit KI-Anbietern statt.

## 5. Optionale Anbindung an Google Fotos
Sofern Sie die optionale Google-Fotos-Auswahl nutzen, erfolgt die Anmeldung direkt über Google OAuth (Google Ireland Limited / Google LLC). LuminaLab erhält ausschließlich Zugriff auf die von Ihnen aktiv im Google Photos Picker ausgewählten Medien und lädt diese lokal auf Ihr Gerät herunter. OAuth-Tokens werden ausschließlich verschlüsselt im Sicherheitsspeicher Ihres Geräts abgelegt.

## 6. Öffnen externer Kartendienste
Wenn Sie im Bildbetrachter oder in der Kartenansicht auf die Standort-Vorschau tippen, öffnet die App über eine standardisierte `geo:`-Verknüpfung die auf Ihrem Gerät installierte Karten-App (z. B. Google Maps) und übergibt die gespeicherten Koordinaten.

## 7. Speicherdauer und Löschung
Alle lokal gespeicherten Medien, Metadaten und API-Schlüssel verbleiben auf Ihrem Gerät, bis Sie diese innerhalb der App löschen, einzelne API-Schlüssel entfernen oder die App vollständig deinstallieren.

## 8. Ihre Rechte nach der DSGVO
Da wir keine personenbezogenen Daten auf eigenen Servern speichern, liegen Ihre Daten vollständig in Ihrer eigenen Kontrolle auf Ihrem Endgerät. Soweit im Einzelfall eine Verarbeitung durch uns stattfindet (z. B. bei Kontaktaufnahme per E-Mail), stehen Ihnen nach der DSGVO die Rechte auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16 DSGVO), Löschung (Art. 17 DSGVO), Einschränkung der Verarbeitung (Art. 18 DSGVO), Datenübertragbarkeit (Art. 20 DSGVO) sowie Beschwerde bei einer Datenschutz-Aufsichtsbehörde (Art. 77 DSGVO) zu.
