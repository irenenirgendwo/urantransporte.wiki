# Transporte

Transporte bestehen grundsätzlich aus ein paar Eckdaten wie Startanlage, Zielanlage, Transportdatum und transportiertem Stoff. Start- und Zielort bestimmen sich nach Ort der Start- bzw. Zielanlage. Darüber hinaus haben sie verschiedene Transportabschnitte und Umschläge, die zusammen so etwas wie eine komplette Transportroute ergeben.

## Transport-Modell

Generelle Funktionalitäten, die den Transport betreffen, befinden sich im Modell transport.rb. Hier kurz die wichtigsten Methoden:
* add(new_transport) fügt beispielsweise alle Daten aus einem anderen Transport dem bestehenden Transport hinzu. Das ist nützlich, wenn zwei Transporte zusammen geführt werden sollen.
* get_transporte_around(datum, plus_minus_tage) sucht Transporte um einen bestimmten Stichtag, wahlweise können auch noch Start- und Zielanlage spezifiziert werden.
* get_start_and_end_datum berechnet aus den einzelnen Transportabschnitten und Umschlägen das Start- und Enddatum des Transports
* sort_abschnitte_and_umschlaege sortiert (für die Transportabschnittsanzeige) die Transporte und Umschläge nach Orten, zweitrangig nach Daten
* get_known_orte sammelt alle in dem Transport vorkommenden Orte (über Anlagen, Transportabschnitte, Umschläge und Beobachtungen) zusammen und gibt eine Liste der Orte aus. Das ist auch nützlich für die Kartendarstellung (in der Variante get_known_orte_with_props)

Alle Funktionalitäten, die angestoßen werden können (zum Beispiel durch eine GET-Anfrage zum Anzeigen) oder ein Absenden eines Formulars finden sich im TransporteController. Von dort werden viele Methoden aus dem Modell auf konkreten Transporten aufgerufen.

# Transportabschnitte

Ein Transport

## Routen

# Umschläge


## Beobachtungen