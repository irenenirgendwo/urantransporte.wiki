Welcome to the urantransporte wiki!

## TODOs
Aktualisierung aus der Besprechung im Dezember

**Wichtig**
- [x] Orte Übersicht
- [ ] Orte-Änderungen

**Allgemein**
- [ ] Meldungen nur oben anzeigen (alle Views)
- [ ] Dokumentation überlegen
- [ ] Eingangsseite überarbeiten (T)
- [ ] Deployment
- [ ] Tests
- [ ] SSL aktivieren

**Orte-Eingabe-Formular**
Vorhanden bei: Anlagenerzeugung, Umschlagsorterzeugung, Beobachtung
Fehlt noch bei: Transportabschnitt (für Start bzw. Zielort des Abschnitts)
- [x] Textfeld für Ortsname
- [ ] Button für Ort auf Karte suchen
- [ ] bei Speichern Ortsname und Koordinaten updaten (Irene)
  - [x] Wenn nur Koordinaten und kein Name eingegeben wurde, Namen automatisch zuordnen
  - [x] Wenn weder Koordinate neu eingegeben noch gespeichert, Koordinate nach Ortsnamen automatisch suchen 
  - [x] Was bei mehreren gefundenen Orten?
    - [x] Öffentlichkeit (nur Beobachtungen): Ort abspeichern ohne Koordinaten (bitte testen)
    - [x] Admins: Auswahlfenster für Ort 
  - [ ] Was bei nicht gefundenen Orten?
    - [ ] Öffentlichkeit: Ort abspeichern ohne Koordinaten
    - [ ] Admins: Ortseingabefenster für neuen Ort (nochmal überarbeiten)


**Orte**
- [ ] Orts-Constraint beim Abspeichern darf Name nicht leer sein (before_save o.ä.)
- [ ] evtl geokit-nominatem einbauen (Ortssuche noch nicht optimal)
- [ ] Orte-Suche mit Pattern (also "Gronau" soll auch "Gronau (Westf)" finden
- [ ] Löschen von Orten überlegen

**CSV-Daten-Assistent**
- [ ] nur ein „Zuordnen“-Button, um alle Anlage auf einmal zuzuordnen
- [ ] neu erstellte Anlage automatisch auswählen
- [ ] bei Anlagen-Erstellung: Unbekannt als default
- [ ] von Atomanlagen statt Anlagen sprechen
- [ ] Maßeinheiten und Umrechnung

**Transporte - Bearbeitung**
- [ ] Transportabschnittsanzeige weg, 
- [ ] Darstellung von Beobachtungen (nur für Redakteuer*innen) und Durchfahrtsorten in Transportanzeige 
- [ ] Transportabschnitte und Umschläge entsprechend des Ablaufs sortieren (Korrektur)
- [ ] Überlegung der Mengendarstellung und Berechnung (Brutto, Netto)
- [x] Quellenangabe bei Transportdarstellung anzeigen (I)

**Transporte - Abruf**
- [ ] Anlagensuche ermöglichen
- [ ] Kalenderdarstellung Transporte verschönern (Tim)
- [ ] Wohnort eingeben und nahegelegene Transporte angezeigt kriegen (Startseite)

**Anlagen**
- [ ] Anlagen zusammenführen
- [ ] Ort-Textfeld in Orte, 
- [ ] Bei Suche auch nach Synonymen suchen

**Beobachtungen**
- [ ] automatische Benachrichtigung von Beobachter*innen

**Authentifizierungssystem (T)**
- [ ] Berechtigungen setzen nach neuem Konzpt
- [ ] nur Links zu Seiten, die auch erlaubt sind
- [x] Rolle im Interface ändern können, ohne Sicherheitslücke einzubauen (hoffentlich...)
- [x] Mit Benutzer*innennamen anmelden können
- [ ] Rolle ändern bei Benutzer*innen-Verwaltung (auch *innen nennen)
- [ ] Löschen-Button auf erster Seite der Benutzer*innenverwaltung weg

##Ideen für nächste Version##

**Schiffe**
- [ ] Fahrtrichtung von Schiffen

**Transporte**
- [ ] Transporte aufspalten (Ist das wirklich notwendig? Ich denke da ist neuer Transport anlegen einfacher)
- [ ] Daten berechnen aus Transporten (z.B. Import / Export - Mengen aus Gronau)

**Anlagen**
- [ ] Integration von http://www.atommuellreport.de/

##Datenmodelle / Datenbank: 
Vorhanden, einzelne Beziehungen sind aber klärungs- bzw. ausbaufähig.
Vorschlag das beim systematischen Ausbauen der Funktionalitäten zu machen.
Entwurf.pdf ist Datenmodellentwurf
- Datenbankmodell-Zeichnung machen und alles eintragen und jeweils aktuell halten für den Überblick