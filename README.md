# IT-Inventar

Inventar-App für Geräte und Stückware (Eingang, Ausgabe mit Unterschrift, Rückgabe, Verlauf, Bestand, Excel-Export).

- Läuft im Browser (iPad, Laptop), kein eigener Server nötig.
- **Dieses Repository enthält nur die App, keine Daten.**
- Die Daten liegen auf dem jeweiligen Gerät und werden per WebDAV mit dem eigenen ownCloud synchronisiert (Ordner `IT-Inventar`, Datei `inventar.json`).
- Zugangsdaten (App-Passwort) bleiben nur auf dem jeweiligen Gerät gespeichert.
- Die App darf per Content-Security-Policy nur mit `cloudius.meduniwien.ac.at` Verbindung aufnehmen.

Verwendete Bibliotheken: SheetJS (`lib/xlsx.mini.min.js`, Apache-2.0), Schrift Atkinson Hyperlegible (OFL).
