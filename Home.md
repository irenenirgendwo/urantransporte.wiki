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
- [ ] bei Speichern Ortsname und Koordinaten updaten
  - [ ] Wenn nur Koordinaten und kein Name eingegeben wurde, Namen automatisch zuordnen
  - [ ] Wenn weder Koordinate neu eingegeben noch gespeichert, Koordinate nach Ortsnamen automatisch suchen (Irene)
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
- [x] <s>Transportabschnitte bearbeiten</s>
- [x] <s>Verkehrsträger- und Anlagenkategorie-Auswahl (I)</s>
- [x] <s>Stoffe, Stoffbezeichnung in Extra Tabelle (I)</s>
- [x] <s>Umschläge (Terminal, Ort, Firma, ...) bearbeiten und zur Ansicht hinzufügen (I)</s>
- [x] <s>Quellenangabe zu Transporten hinzufügen (I)</s>
- [ ] Transportabschnitte besser grafisch darstellen (T)
- [x] Transportabschnitte und Umschläge entsprechend des Ablaufs sortieren
- [x] Transporte zusammenführen (geht beim Tabelleneinlesen schon)
- [ ] Transporte aufspalten (Ist das wirklich notwendig? Ich denke da ist neuer Transport anlegen einfacher)
- [ ] Überlegung der Mengendarstellung und Berechnung (Brutto, Netto)
- [ ] Quellenangabe bei Transportdarstellung anzeigen (I)

**Transporte - Abruf**
- [x] <s>Weiterer Controller für Transportdatenabruf nach frei auswählbaren Kriterien (erste Version)</s>
- [x] <s>Seitenumbruch Transporte-Darstellung</s>
- [ ] Verkehrsträger / Durchfahrtsorte-Eingabe ermöglichen
- [ ] Anlagensuche ermöglichen
- [ ] Kalenderdarstellung Transporte
- [ ] Daten berechnen aus Transporten (z.B. Import / Export - Mengen aus Gronau)
- [ ] Sortierung
- [ ] Wohnort eingeben und nahegelegene Transporte angezeigt kriegen (Startseite)


**Anlagen**
- [ ] Buttons zu hoch
- [ ] Ort-Textfeld in Orte, 
- [ ] Adresse + PLZ löschen (auch aus Modell und Datenbank)
- [ ] Integration von http://www.atommuellreport.de/
- [ ] Bei Suche auch nach Synonymen suchen
- [ ] Parameteranzeige raus (edit)

**Beobachtungen**
- [x] <s>Zuordnung von Beobachtungen zu Transportabschnitten</s>
- [x] <s>Eingabeformular, Fotos hochladen ermöglichen</s>
- [ ] automatische Benachrichtigung von Beobachter*innen
- [x] <s>Quelle von Beobachtungen speichern (öffentlich "Formular"/ nutzer*in)</s>

**Schiffe**
- [x] <s>Schiffe anlegen, anzeigen, bearbeiten</s>
- [x] <s>aktuelle Position</s>
- [x] <s>Übersichtskarte mit allen Schiffen</s>
- [ ] Fahrtrichtung


**Authentifizierungssystem (T)**
- [x] <s>User und Rollen-Tabelle einrichten</s>
- [x] <s>Berechtigungen setzen</s>
- [ ] nur Links zu Seiten, die auch erlaubt sind
- [ ] Rolle im Interface ändern können, ohne Sicherheitslücke einzubauen

**Sonstiges**
- [x] <s>Rudimentäre Eingangsseite</s>
- [ ] Eingangsseite überarbeiten (T)
- [ ] Deployment
- [ ] Tests
- [ ] SSL aktivieren

##Datenmodelle / Datenbank: 
Vorhanden, einzelne Beziehungen sind aber klärungs- bzw. ausbaufähig.
Vorschlag das beim systematischen Ausbauen der Funktionalitäten zu machen.
Entwurf.pdf ist Datenmodellentwurf
- Datenbankmodell-Zeichnung machen und alles eintragen und jeweils aktuell halten für den Überblick