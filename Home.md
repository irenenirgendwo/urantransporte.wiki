Welcome to the urantransporte wiki!

## TODOs
Aktualisierung Dezember-Treffen

**Wichtig**
- [ ] Orte Übersicht
- [ ] Orte-Änderungen

**Allgemein**
- [ ] Meldungen nur oben anzeigen (alle Views)

**Orte-Eingabe-Formular**
- [ ] Textfeld für Ortsname
- [ ] Button für Ort auf Karte suchen
- [ ] bei Speichern Ortsname und Koordinaten updaten (Irene)
  - [ ] Wenn nur Koordinaten und kein Name eingegeben wurde, Namen automatisch zuordnen
  - [ ] Wenn weder Koordinate neu eingegeben noch gespeichert, Koordinate nach Ortsnamen automatisch suchen 
  - [ ] Was bei mehreren gefundenen Orten? /  Was bei nicht gefundenen Orten
    - [ ] Öffentlichkeit: Ort abspeichern ohne Koordinaten
    - [ ] Admins: Auswahlfenster für Or t 

**Orte**
- [ ] Orts-Constraint beim Abspeichern darf Name nicht leer sein (before_save o.ä.)
- [ ] evtl geokit-nominatem einbauen (Ortssuche noch nicht optimal)

**CSV-Daten-Assistent**
- [ ] nur ein „Zuordnen“-Button, um alle Anlage auf einmal zuzuordnen
- [ ] neu erstellte Anlage automatisch auswählen
- [ ] automatische Ergänzung Anlageneingabe
- [ ] von Atomanlagen statt Anlagen sprechen
- [ ] Maßeinheiten und Umrechnung

**Transporte - Bearbeitung**
- [ ] Transportabschnittsanzeige weg, 
- [ ] Darstellugn von Beobachtungen (nur für redakteuer*innen) und Durchfahrtsorten in Transportanzeige 
- [ ] Transportabschnitte und Umschläge entsprechend des Ablaufs sortieren (Korrektur)
- [ ] Überlegung der Mengendarstellung und Berechnung (Brutto, Netto)
- [ ] Quellenangabe bei Transportdarstellung anzeigen (I)

**Transporte - Abruf**
- [ ] Verkehrsträger / Durchfahrtsorte-Eingabe ermöglichen
- [ ] Anlagensuche ermöglichen
- [ ] Kalenderdarstellung Transporte verschönern (Tim)
- [ ] Wohnort eingeben und nahegelegene Transporte angezeigt kriegen (Startseite)

**Anlagen**
- [ ] Buttons zu hoch
- [ ] Ort-Textfeld in Orte, 
- [ ] Adresse + PLZ löschen (auch aus Modell und Datenbank)
- [ ] Integration von http://www.atommuellreport.de/
- [ ] Bei Suche auch nach Synonymen suchen
- [ ] Parameteranzeige raus (edit)

**Beobachtungen**
- [ ] automatische Benachrichtigung von Beobachter*innen

**Authentifizierungssystem (T)**
- [ ] Berechtigungen setzen nach neuem Konzpt
- [ ] nur Links zu Seiten, die auch erlaubt sind
- [ ] Rolle im Interface ändern können, ohne Sicherheitslücke einzubauen
- [ ] Mit Benutzer*innennamen anmelden können
- [ ] Rolle ändern bei Benutzer*innen-Verwaltung (auch *innen nennen)
- [ ] Löschen-Button auf erster Seite der Benutzer*innenverwaltung weg

**Sonstiges**
- [ ] Eingangsseite überarbeiten (T)
- [ ] Deployment
- [ ] Tests
- [ ] SSL aktivieren

##Ideen für nächste Version##

**Schiffe**
- [ ] Fahrtrichtung von Schiffen

**Transporte**
- [ ] Transporte aufspalten (Ist das wirklich notwendig? Ich denke da ist neuer Transport anlegen einfacher)
- [ ] Daten berechnen aus Transporten (z.B. Import / Export - Mengen aus Gronau)

##Datenmodelle / Datenbank: 
Vorhanden, einzelne Beziehungen sind aber klärungs- bzw. ausbaufähig.
Vorschlag das beim systematischen Ausbauen der Funktionalitäten zu machen.
Entwurf.pdf ist Datenmodellentwurf
- Datenbankmodell-Zeichnung machen und alles eintragen und jeweils aktuell halten für den Überblick