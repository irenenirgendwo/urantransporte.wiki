# Transporte

Transporte bestehen grundsätzlich aus ein paar Eckdaten wie Startanlage, Zielanlage, Transportdatum und transportiertem Stoff. Start- und Zielort bestimmen sich nach Ort der Start- bzw. Zielanlage. Darüber hinaus haben sie verschiedene Transportabschnitte und Umschläge, die zusammen so etwas wie eine komplette Transportroute ergeben.

## Transport-Modell

Generelle Funktionalitäten, die den Transport betreffen, befinden sich im Modell `Transport`. Hier kurz die wichtigsten Methoden:
* `add(new_transport) `fügt beispielsweise alle Daten aus einem anderen Transport dem bestehenden Transport hinzu. Das ist nützlich, wenn zwei Transporte zusammen geführt werden sollen.
* `get_transporte_around(datum, plus_minus_tage)` sucht Transporte um einen bestimmten Stichtag, wahlweise können auch noch Start- und Zielanlage spezifiziert werden.
* `get_start_and_end_datum` berechnet aus den einzelnen Transportabschnitten und Umschlägen das Start- und Enddatum des Transports
* `sort_abschnitte_and_umschlaege` sortiert (für die Transportabschnittsanzeige) die Transporte und Umschläge nach Orten, zweitrangig nach Daten
* `get_known_orte` sammelt alle in dem Transport vorkommenden Orte (über Anlagen, Transportabschnitte, Umschläge und Beobachtungen) zusammen und gibt eine Liste der Orte aus. Das ist auch nützlich für die Kartendarstellung (in der Variante get_known_orte_with_props)

##TransporteController und -Views

Alle Funktionalitäten, die angestoßen werden können (zum Beispiel durch eine GET-Anfrage zum Anzeigen) oder ein Absenden eines Formulars finden sich im `TransporteController`. Von dort werden viele Methoden aus dem Modell auf konkreten Transporten aufgerufen. Die entsprechenden Routen zu den möglichen Methoden gibt es in config/routes.rb.

Hier eine kurze Übersicht über die Methoden:
* `new, edit, create, update, destroy`: Diese Standard-Methoden dienen zum Anlegen neuer Transporte, Updaten bestehender oder Löschen von Transporten. Mit new und edit wird dabei jeweils ein Formular zum Erstellen bzw. Bearbeiten des Transports angezeigt, mit create und update die entsprechende Aktion beim Absenden des Formulars ausgeführt.
* `set_aehnliche_transporte_options`: Diese Methode ermöglicht das Anzeigen von ähnlichen Transporten zu diesem Transport, also welchen um das gleiche Datum herum, gleichem Start- oder Zielort. Dabei wird die Methode 'get_transporte_around_options' aus dem Transport-Modell benutzt.


## AbfrageController und -Views

Der AbfrageController gehört eigentlich auch zu den Transporten. Er ermöglicht verschiedene Suchfunktionen auf den Transporten.

# Transportabschnitte

Ein Transport

## Routen

# Umschläge


## Beobachtungen