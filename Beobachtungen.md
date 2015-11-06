Transport-Beobachtungen können sowohl von außen stehenden über ein öffentliches Formular gemacht werden als auch von eingeloggten Benutzer*innen, darüber ist dann die Verifikation der Richtigkeit leichter. Damit die Beobachtungen einen Sinn haben, können sie bestimmten Transporten zugeordnet werden (bzw. eigentlich korrekt den Transportabschnitten). 

## Beobachtung

Eine Beobachtung besteht mindestens aus einer Ankunftszeit (also einer Beobachtungszeit) und einem Beobachtungsort. Darüber hinaus enthält eine Beobachtung viele zusätzliche, mögliche Angaben über den Transport wie Fahrtrichtung, Kennzeichnung, Verkehrsmittel, Beschreibung, Begleitung, ein Verweis auf ein Foto. Darüber hinaus kann einer Beobachtung ein Transportabschnitt und ein Schiff zugeordnet werden. Das Modell zur Beobachtung enthält darüber hinaus jedoch keine Methoden

## Eingabe (BeobachtungenController)

Die Eingabe einer Beobachtung erfolgt über ein Formular, welches sortiert verschiedene Angaben zu der gemachten Beobachtung abfragt - erst Grunddaten über Ort und Zeit, dann über nähere Beschreibungen. Benutzt werden dabei die `new`, `create`, `load_foto`, `update_foto` und `danke`-Methode des BeobachtungenController.

Zunächst wird dabei über new das Formular angezeigt. Hier wird zur Ortseingabe das `ort_eingabe`-Template aus den Orte-Views eingebunden. Mittels Javascript wird je nach Auswahl des Verkehrträgers ein bestimmter zusätzlicher Teil des Formulars (beispielsweise zur Farbe der Lok) eingeblendet.  Das dafür notwendige Java- bzw. CoffeeScript findet sich in app/assets/javascripts/beobachtungen.js.coffee. Bei Schiffen kann ein Schiff aus einer Liste ausgewählt werden und der Beobachtung zugeordenet werden, so ist es möglich zu identifizieren, wo das Schiff schonmal gesichtet wurde.

Mit der Bestätigung des Formulars wird mit der Methode `create` eine neue Beobachtung erzeugt - wenn Ort und Ankunftszeit eingegeben wurden. Wenn kein Foto ausgewählt wurde, wird gleich eine danke-Seite eingeblendet (View `danke`), sonst kommt die eingebende Person zur Foto-upload-Seite die mit der Methode und dem View `load_foto` angezeigt wird (die Beobachtungs-Identifikationsnummer wird weiter übergeben). Nach dem Ausfüllen dieses Formulars und Hochladen des Fotos (in den Ordner public/fotos) mittels der Methode `update_foto` wird nun das danke-Formular angezeigt. 

Eingeloggte Personen bekommen keine Danke-Seite angezeigt sondern stattdessen die angelegte Beobachtung mit einer Bestätigungsnotiz, dass sie erfolgreich angelegt wurde bzw. das Foto erfolgreich hochgeladen wurde.

## Anzeige und Bearbeitung (BeobachtungenController)

Die Anzeige einer Beobachtung erfolgt über die Methode show im `BeobachtungenController`. Dabei ist es nach Rechten unterschiedlich was Personen können:
* Nicht angemeldete Personen sehen die Beobachtung mit Grunddaten und Beschreibung (mit den beiden Templates `show_beschreibung` und `show_eckdaten`), können aber nichts ändern.
* Subscriber, also angemeldete Personen sehen die Beobachtung und können die eigene Beobachtung ändern oder um ein Foto ergänzen. Geprüft wird die Berechtigung mit Hilfe von `edit_allowed?(username)` im `SessionsHelper`.
* Editoren und Administrator*innen (geprüft über `is_editor?`) können alle Beobachtungen ändern, löschen, Fotos dazu hochladen und den Beobachtungen Transportabschnitte zuordnen (oder den zugeordneten Abschnitt ansehen), dazu gibt es in der Anzeige ein zusätzliches Template `show_transportabschnitt`.

Die Bearbeitung und Löschung erfolgt über die Methoden `edit`, `update` und `destroy` des Controllers, die Ergänzung um ein Foto mit den Methoden `load_foto` und `update_foto`.

### Zuordnen von Transportabschnitten (BeobachtungenController)

Ist bereits ein Transportabschnitt zugeordnet, wird der zugehörige Transport zusammen mit dem Transportabschnitt als Verlinkung in der Beobachtung angezeigt im Template `show_transportabschnitt`. 

Wenn das noch nicht geschehen ist, werden mögliche passende Transportabschnitte und passende Transporte angezeigt. Diese werden in der show-Methode ermittelt über die Methode `get_abschnitte_from_time` des Transportabschnitt-Modells und die Methode `get_transporte_around` des [Transport-Modells](https://github.com/irenenirgendwo/urantransporte/wiki/Dokumentation---Transporte#transport-modell). Übergeben werden müssen jeweils das Beobachtungsdatum und bei den Transporten Toleranz-Tage, um die gesucht werden soll. 

Die Toleranztage können direkt angepasst werden, dabei hilft eine Javascript-Methode, `beobachtung_toleranz_tage()` in app/assets/javascripts/application.js, welche mit den eingetragen Tagen die Methode set_toleranz_tage im `BeobachtungenController` aufruft, welche das `show_transportabschnitt`-Template mit den neuen gefundenen Transporten und Transportabschnitten aktualisiert.

Wird ein möglicher Transportabschnitt angezeigt, kann dieser gleich zugeordnet werden. Dazu wird die Methode `abschnitt_zuordnen `im `BeobachtungenController` aufgerufen, die den Transportabschnitt der Beobachtung auf den ausgewählten Abschnitt setzt.

Wird kein Transportabschnitt, sondern ein passender Transport auserwählt, der noch keinen passenden Transportabschnitt hat, kann über "Transportabschnitt anlegen" direkt ein passender Transportabschnitt angelegt werden. Dabei werden Beobachtungs- und Transportdaten als Eingabehilfe angezeigt. Dann erfolgt über den `TransportabschnitteController` mittels den Methoden `new` und `create` die Erstellung des Transportabschnittes und dann wird automatisch die Methode `abschnitt_zuordnen `im `BeobachtungenController` aufgerufen und der neu erstellte Transportabschnitt der Beobachtung zugeordnet.

Das Löschen einer Zuordnung ist über die Methode `delete_zuordnung` möglich.

## Übersicht über die Beobachtungen (BeobachtungeController#index)

Die Übersicht über die Beobachtungen erfolgt über die Methode `index` des `BeobachtungenControllers`. Dabei werden standardmäßig nur die keinem Transport zugeordneten Beobachtungen angezeigt um eine direkte Bearbeitung zu ermöglichen. Es ist aber über einen Parameter (und eine seitliche Auswahlbox im View) auch umstellbar, dass alle oder nur die zugeordneten Beobachtungen angezeigt werden. Eine Sortierung nach Datum ist noch nicht möglich.