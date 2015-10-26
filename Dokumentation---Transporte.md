# Transporte

Transporte bestehen grundsätzlich aus ein paar Eckdaten wie Startanlage, Zielanlage, Transportdatum und transportiertem Stoff. Start- und Zielort bestimmen sich nach Ort der Start- bzw. Zielanlage. Darüber hinaus haben sie verschiedene Transportabschnitte und Umschläge, die zusammen so etwas wie eine komplette Transportroute ergeben.

## Transport-Modell

Generelle Funktionalitäten, die den Transport betreffen, befinden sich im Modell `Transport`. Hier kurz die wichtigsten Methoden:
* `add(new_transport) `fügt beispielsweise alle Daten aus einem anderen Transport dem bestehenden Transport hinzu. Das ist nützlich, wenn zwei Transporte zusammen geführt werden sollen.
* `get_transporte_around(datum, plus_minus_tage)` sucht Transporte um einen bestimmten Stichtag, wahlweise können auch noch Start- und Zielanlage spezifiziert werden.
* `get_start_and_end_datum` berechnet aus den einzelnen Transportabschnitten und Umschlägen das Start- und Enddatum des Transports
* `sort_abschnitte_and_umschlaege` sortiert (für die Transportabschnittsanzeige) die Transporte und Umschläge nach Orten, zweitrangig nach Daten
* `get_known_orte` sammelt alle in dem Transport vorkommenden Orte (über Anlagen, Transportabschnitte, Umschläge und Beobachtungen) zusammen und gibt eine Liste der Orte aus. Das ist auch nützlich für die Kartendarstellung (in der Variante `get_known_orte_with_props`)

##TransporteController und -Views

Alle Funktionalitäten, die angestoßen werden können (zum Beispiel durch eine GET-Anfrage zum Anzeigen) oder ein Absenden eines Formulars finden sich im `TransporteController`. Von dort werden viele Methoden aus dem Modell auf konkreten Transporten aufgerufen. Die entsprechenden Routen zu den möglichen Methoden gibt es in config/routes.rb.

Hier eine kurze Übersicht über die Methoden:
* `new, edit, create, update, destroy`: Diese Standard-Methoden dienen zum Anlegen neuer Transporte, Updaten bestehender oder Löschen von Transporten. Mit new und edit wird dabei jeweils ein Formular zum Erstellen bzw. Bearbeiten des Transports angezeigt, mit create und update die entsprechende Aktion beim Absenden des Formulars ausgeführt.
* `set_aehnliche_transporte_options`: Diese Methode ermöglicht das Anzeigen von ähnlichen Transporten zu diesem Transport, also welchen um das gleiche Datum herum, gleichem Start- oder Zielort. Dabei wird die Methode 'get_transporte_around_options' aus dem Transport-Modell benutzt.
* `union` fügt mit der Methode add aus dem Transport-Modell einen anderen Transport zu diesem hinzu (dabei wird der hinzugefügte Transport gelöscht).
* `show` zeigt einen Transport an. Die Transportabschnitte und Umschläge werden mit der `sort_abschnitte_and_umschlaege`-Methode aus dem Transport-Modell sortiert und entsprechend in einer grafischen Darstellung ausgegeben. Weiterhin werden alle Orte mit den entsprechenden Methoden aus dem Transport-Modell berechnet um eine Kartendarstellung zu ermöglichen. Die Kartendarstellung benutzt die json-Ausgabe der show-Funktion, welche die Orte und Routen entsprechend verarbeitbar aufbereitet. Mit der Javascript-Funktion allOrteMap aus der Datei geomap.js (in app/assets/javascript) werden diese json-Daten dann in die Karte integriert.

## AbfrageController und -Views

Der `AbfrageController` gehört eigentlich auch zu den Transporten. Er ermöglicht verschiedene Suchfunktionen auf den Transporten und eine unterschiedliche Darstellung der Ergebnisse.

Hier die Methoden:
* `index` zeigt die Abfragemaske mit verschiedenen Themenbereichen zur Auswahl. Für Auswahlboxen werden die in der Datenbank enthaltenen Stoffe, Anlagenkategorien und Anlagen geladen. Der View besteht aus einem großen Formular, bei dem entsprechende Eingaben (unter anderem auch der Radius um einen Ort) möglich sind.
* `show` berechnet mit der Methode `calculate_transporte` die Transporte entsprechend der Auswahl. Dabei wird nach und nach die Abfrage mit den Parametern weiter eingeschränkt. Zur Umkreissuche wird das Gem leafleet benutzt. Alle gefundenen Transporte werden dann in einer Liste dargestellt.
* `calendar` berechnet ebenfalls erst die Transporte, dann aber auch noch Transporte geordnet nach Tag um die Transporte in einem Jahreskalender anzeigen zu können.