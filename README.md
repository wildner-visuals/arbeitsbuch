# Arbeitsbuch

Private Web-App für Berichtsheft, Materialverbrauch und Vorfall-Notizen.
Alle Daten liegen nur im Browser des jeweiligen Geräts (kein Server, keine Anmeldung).
Im Reiter „Sichern“ kann man eine Sicherungsdatei exportieren und wiederherstellen.

## 22. Dezember 2026: tiefe Prüfung
- Behoben: Gelöschte Einträge kamen nach dem Cloud-Abgleich sofort wieder; ein kaputter Eintrag (ohne Produkt) legte die App lahm; Doppeltipp auf „Speichern“ meldete fälschlich Pflichtfelder.
- Neu: Entwurf übersteht Neuladen, „Woche fürs Berichtsheft kopieren“, dunkle Ansicht, öffnet auch ohne Internet (`sw.js`, bei Änderungen VERSION erhöhen).
- Offen: Die App-Sperre greift nur beim Öffnen, nicht nach langem Hintergrund.

## 22. Dezember 2026: Löschen gilt überall
- Gelöschtes verschwindet jetzt auch in der Cloud und auf anderen Geräten (Julius). Übertragen wird nur ID und Löschzeit; je Eintrag gewinnt der neuere Stand, eine spätere Änderung auf einem anderen Gerät bleibt also erhalten.
- Behoben: Was während eines laufenden Abgleichs eingetragen wurde, konnte verloren gehen.
- Offen: Geräte mit alter Fassung löschen erst richtig, wenn sie die neue geladen haben (auch die Kopie in Jarvis). Vor dem 22. Dezember Gelöschtes, das aus der Cloud zurückkam, muss einmal neu gelöscht werden.

## 25. Dezember 2026: Zoom aus
- Zwei-Finger-Zoom ist jetzt auch hier gesperrt (`zoomsperre.js`). Warum: Julius will in keiner App ungewollt zoomen. Folge: auch das Foto im Vollbild lässt sich nicht aufziehen. Nicht am iPhone geprüft.
