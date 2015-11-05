Transport-Beobachtungen können sowohl von außen stehenden über ein öffentliches Formular gemacht werden als auch von eingeloggten Benutzer*innen, darüber ist dann die Verifikation der Richtigkeit leichter. Damit die Beobachtungen einen Sinn haben, können sie bestimmten Transporten zugeordnet werden (bzw. eigentlich korrekt den Transportabschnitten).

## Beobachtung

Eine Beobachtung besteht mindestens aus einer Ankunftszeit (also einer Beobachtungszeit) und einem Beobachtungsort. Darüber hinaus enthält eine Beobachtung viele zusätzliche, mögliche Angaben über den Transport wie Fahrtrichtung, Kennzeichnung, Verkehrsmittel, Beschreibung, Begleitung, ein Verweis auf ein Foto. Darüber hinaus kann einer Beobachtung ein Transportabschnitt und ein Schiff zugeordnet werden.

## Eingabe

Die Eingabe einer Beobachtung erfolgt über ein Formular, welches sortiert verschiedene Angaben zu der gemachten Beobachtung abfragt - erst Grunddaten über Ort und Zeit, dann über nähere Beschreibungen. Benutzt werden dabei die `new`, `create`, `load_foto`, `update_foto` und `danke`-Methode des BeobachtungenController.
Zunächst wird dabei über new das Formular angezeigt. Hier wird zur Ortseingabe das `ort_eingabe`-Template aus den Orte-Views eingebunden. Mittels Javascript wird je nach Auswahl des Verkehrträgers ein bestimmter zusätzlicher Teil des Formulars (beispielsweise zur Farbe der Lok) eingeblendet. Das dafür notwendige Java- bzw. CoffeeScript findet sich in app/assets/javascripts/beobachtungen.js.coffee.
Mit der Bestätigung des Formulars wird mit der Methode `create` eine neue Beobachtung erzeugt - wenn Ort und Ankunftszeit eingegeben wurden. Wenn kein Foto ausgewählt wurde, wird gleich eine danke-Seite eingeblendet (View `danke`), sonst kommt die eingebende Person zur Foto-upload-Seite die mit der Methode und dem View `load_foto` angezeigt wird (die Beobachtungs-Identifikationsnummer wird weiter übergeben). Nach dem Ausfüllen dieses Formulars und Hochladen des Fotos (in den Ordner public/fotos) mittels der Methode `update_foto` wird nun das danke-Formular angezeigt. 
Eingeloggte Personen bekommen keine Danke-Seite angezeigt sondern stattdessen die angelegte Beobachtung mit einer Bestätigungsnotiz, dass sie erfolgreich angelegt wurde bzw. das Foto erfolgreich hochgeladen wurde.

## Anzeige und Bearbeitung
