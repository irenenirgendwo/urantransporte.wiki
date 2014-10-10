Welcome to the urantransporte wiki!

##Datenmodelle / Datenbank: 
Vorhanden, einzelne Beziehungen sind aber klärungs- bzw. ausbaufähig.
Vorschlag das beim systematischen Ausbauen der Funktionalitäten zu machen.
Entwurf.pdf ist Datenmodellentwurf
- Datenbankmodell-Zeichnung machen und alles eintragen und jeweils aktuell halten für den Überblick

## Funktionalitäten

**Transporte - Bearbeitung**
- [x] Transportabschnitte bearbeiten
- [ ] Transportabschnitte besser grafisch darstellen (T)
- [ ] Transportabschnitte und Umschläge entsprechend des Ablaufs sortieren
- [x] Verkehrsträger- und Anlagenkategorie-Auswahl (I)
- [x] Stoffe, Stoffbezeichnung in Extra Tabelle (I)
- [ ] Transporte zusammenführen (geht beim Tabelleneinlesen schon)
- [ ] Transporte aufspalten
- [x] Umschläge (Terminal, Ort, Firma, ...) bearbeiten und zur Ansicht hinzufügen (I)
- [ ] Überlegung der Mengendarstellung und Berechnung (Brutto, Netto)
- [x] Quellenangabe zu Transporten hinzufügen (I)
- [ ] Quellenangabe bei Transportdarstellung anzeigen (I)

**Transporte - Abruf**
- [x] Weiterer Controller für Transportdatenabruf nach frei auswählbaren Kriterien (erste Version)
- [ ] Verkehrsträger / Durchfahrtsorte-Eingabe ermöglichen
- [ ] Anlagensuche ermöglichen
- [ ] Kalenderdarstellung Transporte
- [ ] Daten berechnen aus Transporten (z.B. Import / Export - Mengen aus Gronau)
- [x] Seitenumbruch Transporte-Darstellung
- [ ] Sortierung

**CSV-Daten-Assistent**
- [x] funktionsfähige Version
- [x] Verbesserung Benutzer*innenoberfläche Anlagenzuordnung (T)
- [ ] nur ein „Zuordnen“-Button, um alle Anlage auf einmal zuzuordnen
- [ ] neu erstellte Anlage automatisch auswählen
- [ ] automatische Ergänzung Anlageneingabe
- [ ] von Atomanlagen statt Anlagen sprechen, Bug bei URENCO/NL Eingabe.
- [ ] Maßeinheiten und Umrechnung

**Anlagen**
- [x] Kartenauswahl des Ortes
- [x] kleines Anlagenformular für Einlese-Anlagenerstellung
- [ ] Suche in Karte zur einfachereren Orientierung
- [x] Anlagentyp (AKW, Brennelementefabrik, etc.)
- [ ] Integration von http://www.atommuellreport.de/

**Beobachtungen**
- [ ] Eingabeformular
- [ ] automatische Benachrichtigung von Beobachter*innen
- [ ] Quelle von Beobachtungen speichern (öffentlich / nutzer*in)
- [ ] Zuordnung von Beobachtungen zu Transportabschnitten

**Authentifizierungssystem (T)**
- [ ] Öffentlich: Beobachtungseingabe, Datenabruf
- [ ] Eingeschränkt: Listen einlesen, Daten verändern
- [ ] User und Rollen-Tabelle einrichten

**Sonstiges**
- [x] Rudimentäre Eingangsseite
- [ ] Eingangsseite überarbeiten
- [ ] Deployment
- [ ] Tests
- [ ] SSL aktivieren

## Konstanten
**Verkehrsträger**
 - LKW, Bahn, Schiff, Flugzeug, unbekannt

**Anlagen-Kategorien**
- AKW
- Urananreicherung
- Brennelementefertigung
- Konversionsanlage
- Uranabbau
- Atommülllager
- Wiederaufarbeitung
- Dummy (für ungenaue Daten, z.B. wissen nur das Frankreich)
- Sonstiges
