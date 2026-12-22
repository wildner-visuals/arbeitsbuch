# Arbeitsbuch

Private Web-App für Berichtsheft, Materialverbrauch und Vorfall-Notizen.
Alle Daten liegen nur im Browser des jeweiligen Geräts (kein Server, keine Anmeldung).
Im Reiter „Sichern“ kann man eine Sicherungsdatei exportieren und wiederherstellen.

## 22. Dezember 2026: tiefe Prüfung
- Behoben: Gelöschte Einträge kamen nach dem Cloud-Abgleich sofort wieder; ein kaputter Eintrag (ohne Produkt) legte die App lahm; Doppeltipp auf „Speichern“ meldete fälschlich Pflichtfelder.
- Neu: Entwurf übersteht Neuladen, „Woche fürs Berichtsheft kopieren“, dunkle Ansicht, öffnet auch ohne Internet (`sw.js`, bei Änderungen VERSION erhöhen).
- Offen: Gelöschtes bleibt in der Cloud (cloud.js vereinigt nur) und auf anderen Geräten sichtbar. Die App-Sperre greift nur beim Öffnen, nicht nach langem Hintergrund.
