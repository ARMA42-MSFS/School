ReservePlanung V2.15.9

Aktuelle Version: V2.15.9

ReservePlanung V2.14

NEU
- Maximal ein neuer Einsatz pro Datum. Vorhandene Einsätze können bearbeitet werden.
- Bereits gespeicherte doppelte Alt-Einträge werden NICHT gelöscht. Sie bleiben erhalten.
- Entfernung in km als einfache Strecke je Einsatz manuell eintragen, Hin-/Rückfahrt optional.
- Wohnort/Startadresse nur unter Einstellungen lokal speichern.
- Monatlicher Word-Export als echte .docx-Datei mit erfassten Kilometern.
- Backup als JSON, Wiederherstellung mit Bestätigung.

DATENMIGRATION
Der bisherige lokale Schlüssel reservepilot-v2.5 wird absichtlich weiterverwendet. Beim Update auf derselben GitHub-Pages-Adresse und im selben Browserprofil bleiben die bestehenden Einträge erhalten. Vor der Aktualisierung nach Möglichkeit ein Backup erstellen. Ein Wechsel der Domain oder das Löschen von Browserdaten kann lokale Daten unzugänglich machen.

KILOMETER
Die PWA berechnet keine Routenentfernung automatisch. Kilometer werden manuell anhand der tatsächlich gefahrenen Strecke eingetragen. Der Export kennzeichnet fehlende Angaben ausdrücklich als offen. Für Hin- und Rückfahrt wird die einfache Strecke verdoppelt.

INSTALLATION
ZIP entpacken, sämtliche Dateien auf GitHub Pages hochladen. HTTPS ist für Service Worker/PWA erforderlich.

V2.14: Route in Google Maps direkt im Einsatzformular öffnen. Start ist die lokal gespeicherte Wohnadresse, sonst aktueller Standort. Kilometer werden weiterhin manuell eingetragen.

V2.14.1: Kalender-Raster und Touch-Bedienung überarbeitet. Monatswechsel, Monatslängen, belegte Tage und Bearbeiten vorhandener Einsätze abgesichert. Keine Datenmigration oder Löschung.

V2.14.2: Kritischer Laufzeitfehler behoben: Maps-Button fehlte im HTML, während JavaScript ihn voraussetzte. Dadurch wurde die gesamte App-Initialisierung vor dem Kalender abgebrochen.

V2.15: Kilometer-Stammdatenbank pro Schule und Wohnadresse; neue Schulen manuell hinzufügen. Historische Einsatzkilometer bleiben unverändert. Monatssumme, Word-Bericht und Backup-Erinnerung verbessert. Daten bleiben im bisherigen lokalen Speicher.

V2.15.1: Alle 21 bislang hinterlegten Schulstammdaten werden in der lokalen Schuldatenbank ergänzt. Bestehende Einträge und ihre Indizes werden nicht verändert. Fehlende Adressen/Telefonnummern werden aus der vorhandenen App-Stammliste ergänzt. Kilometer werden nicht erfunden und bleiben bis zur manuellen Eingabe offen.

V2.15.3: Word-Monatsbericht mit Querformat, kontrastreicher Kopfzeile, alternierenden Zeilenfarben, Summenzeile, Datum, Einsatzzeit und lesbaren Kilometerwerten. Berechnungslogik unverändert.

V2.15.4: Word-Export im Hochformat, Tabelle nur Datum, Schule und Kilometer inklusive Gesamtsumme.

V2.15.5: Kilometer der 21 vordefinierten Schulen schreibgeschützt. Manuell hinzugefügte Schulen behalten die Bearbeitungsmöglichkeit. Historische Einsatzkilometer werden nicht überschrieben.

V2.15.6: Kilometeränderungen ausschließlich bei manuell hinzugefügten Schulen. Für die 21 Stammschulen auch beim Speichern serverloser App-Logik gesperrt. Historische Einsatzkilometer bleiben erhalten.

RELEASE: V2.15.6 STABLE
Eingefrorener Versionsstand. Vorhandene Daten bleiben unter dem unveränderten lokalen Speicherschlüssel. Statische Prüfungen und ein simuliertes Initialisieren der App wurden durchgeführt; ein echter Android-Touch- und Offline-Test ist nicht bestätigt.

V2.15.7: Schulkurznamen im Kalender, Statusfarben für vergangene/heutige/zukünftige Einsätze, Kilometerprüfung vor Word-Export, validierter Backup-Import mit Sicherheitskopie und 14-Tage-Backuphinweis. Bestehender lokaler Speicher bleibt erhalten.

V2.15.8: Einsatz kopieren (ohne Notiz), Wochenübersicht, Unterschriftsfeld im Word-Bericht, Monatsabschluss mit Sperre/Entsperre und schreibgeschützte Datenprüfung. Bestehender localStorage-Key unverändert.

V2.15.9: Bayerische Schulferien 2026/27 nach Kultusministerium und landesweite Feiertage im Kalender markiert. Mehrtägige Einsätze (max. 90 Tage) überspringen Wochenenden, Feiertage, Ferien, belegte und gesperrte Tage. Schulsteckbriefe für Parkplatz, Beginn, Pausen und Hinweise lokal gespeichert. Keine Änderungen an bestehenden Einsätzen.

V2.16 DESIGN ONLY: Kalender, Glass-Karten, Bottom-Navigation, Schulkarten, Touchflächen und mobile Darstellung überarbeitet. app.js, Datenmodell und Speicherlogik bleiben unverändert.

V2.16.1: Offizielle bayerische Schulferien für die Kalenderjahre 2027, 2028 und 2029 (einschließlich der jeweiligen Weihnachtsferien über den Jahreswechsel) ergänzt. Quelle: BayMBl. 2022 Nr. 747, Ferienordnung bis 2029/2030. Vorhandene Einsätze, Schul- und Kilometerdaten sowie Design unverändert.

V2.17: Reines Designupdate mit Liquid Glass 2.0, Premium-Kalender, neuen Schulkarten, Buttonfeedback, schwebender Navigation, ruhigerem Hintergrund, Statistik-Kacheln, Formularen, Statusfarben und systemabhängigem Dark Mode. JavaScript und Daten unverändert.

RELEASE V2.17 STABLE: Designstand V2.17 eingefroren. App-Logik, Datenbank und localStorage-Schlüssel unverändert. Technische Syntax-/DOM-/ZIP-Prüfungen durchgeführt; Android-Touch- und Offline-Langzeittest nicht bestätigt.

V2.17.1: Samstag und Sonntag im Kalender dunkler dargestellt. Nur CSS und Versionsanzeige/Cache angepasst; V2.17 STABLE bleibt unverändert.

V2.17.2: Wochenend-Dark-Mode korrigiert. Frühere background:...!important-Regeln konnten background-color überdecken. Wochenenden nutzen jetzt eine explizite background-Überschreibung; belegte Wochenenden bleiben farbig, werden aber abgedunkelt. JavaScript und lokale Daten unverändert.

V2.17.3 Display-Fix: Ferien/Feiertage behalten am Wochenende ihre Farbe. Belegte Wochenenden werden nur über eine Hintergrundüberlagerung abgedunkelt; Zahlen und Schulnamen bleiben hell. JavaScript und gespeicherte Daten unverändert.

RELEASE: V2.18 FINAL. Eingefrorener Stand auf Basis V2.17.3 mit Wochenend-/Ferien-/Feiertags-CSS-Korrekturen. App-Logik, Datenstruktur und localStorage-Key unverändert. Technische Prüfungen durchgeführt; Android-Touch- und Offline-Langzeittest nicht bestätigt.
