Welcome to the urantransporte wiki!

## TODOs
Aktualisierung aus der Besprechung im März

**Allgemein**
- [ ] Meldungen nur oben anzeigen (alle Views)
- [ ] Eingangsseite überarbeiten (T)
- [ ] Deployment
- [ ] SSL aktivieren

**Orte-Eingabe-Formular**
Vorhanden bei: Anlagenerzeugung, Umschlagsorterzeugung, Beobachtung
Fehlt noch bei: Transportabschnitt (für Start bzw. Zielort des Abschnitts)
- [x] Textfeld für Ortsname
- [x] Button für Ort auf Karte suchen
- [ ] bei Speichern Ortsname und Koordinaten updaten (Irene)
  - [x] Wenn nur Koordinaten und kein Name eingegeben wurde, Namen automatisch zuordnen
  - [x] Wenn weder Koordinate neu eingegeben noch gespeichert, Koordinate nach Ortsnamen automatisch suchen 
  - [x] Was bei mehreren gefundenen Orten?
    - [x] Öffentlichkeit (nur Beobachtungen): Ort abspeichern ohne Koordinaten (bitte testen)
    - [x] Admins: Auswahlfenster für Ort 
  - [ ] Was bei nicht gefundenen Orten?
    - [x] Öffentlichkeit: Ort abspeichern ohne Koordinaten
    - [ ] Admins: Ortseingabefenster für neuen Ort (nochmal überarbeiten)


**Orte**
- [x] Orts-Constraint beim Abspeichern darf Name nicht leer sein (before_save o.ä.)
- [ ] evtl geokit-nominatem einbauen (Ortssuche noch nicht optimal)
- [x] Orte-Suche mit Pattern (also "Gronau" soll auch "Gronau (Westf)" finden. Schon erledigt? Tut jedenfalls.
- [ ] Löschen von Orten überlegen
  - [ ] evtl. Bereinigen der Orte (d.h. automatisches Löschen aller nicht-referenzierten Orte)

**CSV-Daten-Assistent**
- [ ] von Atomanlagen statt Anlagen sprechen
- [x] Maßeinheiten und Umrechnung

**Transporte - Bearbeitung**
- [x] Transportabschnittsanzeige weg, alles auf eine Seite 
- [x] Darstellung von Beobachtungen (nur für Redakteuer*innen) und Durchfahrtsorten in Transportanzeige (aktuell: verlinkt, ausreichend?)
- [ ] Darstellung von mehr Infos zu den Punkten auf der Karte bei drüber fahren (evtl. Beobachtungsbild o.ä.)
- [ ] Transportabschnitte und Umschläge entsprechend des Ablaufs sortieren (Korrektur)
- [x] Überlegung der Mengendarstellung und Berechnung (Brutto, Netto) (aktuell ausreichend)
- [x] Quellenangabe bei Transportdarstellung anzeigen (I)

**Transporte - Abruf**
- [ ] Kalenderdarstellung Transporte verschönern (Tim)
- [ ] Wohnort eingeben und nahegelegene Transporte angezeigt kriegen (Startseite)

**Anlagen**
- [x] Ort-Textfeld in Orte, 
- [ ] Bei Suche auch nach Synonymen suchen


##Ideen für nächste Version##

**Allgemein**
- [ ] Dokumentation überlegen
- [ ] Tests

**CSV-Daten-Assistent**
- [ ] nur ein „Zuordnen“-Button, um alle Anlage auf einmal zuzuordnen
- [x] neu erstellte Anlage automatisch auswählen

**Schiffe**
- [ ] Fahrtrichtung von Schiffen

**Transporte**
- [ ] Transporte aufspalten (Ist das wirklich notwendig? Ich denke da ist neuer Transport anlegen einfacher)
- [ ] Daten berechnen aus Transporten (z.B. Import / Export - Mengen aus Gronau)
- [ ] Abruf: Auswahl Start/Ziel-Anlage verbessern
- [ ] Überlegung der Mengendarstellung und Umrechnung (Brutto, Netto, Behälter) 

**Anlagen**
- [ ] Anlagen zusammenführen
- [ ] Integration von http://www.atommuellreport.de/

**Beobachtungen**
- [ ] automatische Benachrichtigung von Beobachter*innen

##Datenmodelle / Datenbank: 
Vorhanden, einzelne Beziehungen sind aber klärungs- bzw. ausbaufähig.
Vorschlag das beim systematischen Ausbauen der Funktionalitäten zu machen.
Entwurf.pdf ist Datenmodellentwurf
- Datenbankmodell-Zeichnung machen und alles eintragen und jeweils aktuell halten für den Überblick