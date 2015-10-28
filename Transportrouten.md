# Routen (TODO)

Transportrouten bestehen aus einer Liste von Orten, die in einer bestimmten Reihenfolge abgefahren werden. Damit sollen Transportwege abgebildet werden, die öfter genommen werden. Routen sollen so angelegt werden, dass jeweils ein Transportabschnitt einer Route zugeordnet werden kann, Beispiel ist ein Zugtransport von Maschen nach Hagen-Vorhalle. Darüber können für einen bestimmten Ort leichter die Transporte gefunden werden, die vermutlich durch diesen Ort gefahren sind, wenn er auf einer bestimmten, sich wiederholenden Route liegt und es müssen nicht für jeden Transport alle Durchfahrtsorte angegeben werden. 

### Durchfahrtsorte
Jede Route besteht aus einer Ansammlung von Durchfahrtsorten. Die Durchfahrtsort-Tabelle stellt die Verknüpfungstabelle zwischen Route und Ort dar. Zusätzlich zu Orts- und Routenverknüpfung wird hier eine "reihung" gespeichert, welche die Reihenfolge der Orte auf der Route bestimmt. Bei einer Route beginnt stets die Reihung mit 1 und es folgen weitere darauffolgende Zahlen. Jeder Ort kann nur einmal als Durchfahrtsort einer Route angelegt werden.

Das Durchfahrtsort-Modell ist relativ langweilig. 

Im DurchfahrtsorteController gibt es die Methoden `new`, `create` und `destroy` zum Anlegen und Löschen eines Durchfahrtsorts - auf Methoden zum Editieren wurde wegen der Einfachheit des Durchfahrtsort-Anlegens verzichtet. Dabei wird das new-Formular über die Anzeige einer ausgewählten Route ansteuerbar, die Route ist also bereits festgelegt. Beim Anlegen muss neben dem Ort dann also nur noch der Index angegeben werden, wo der Ort eingefügt werden soll.
Mit den Methoden `schiebe_hoch` und `schiebe_runter` ist es möglich einen Durchfahrtsort innerhalb einer Route zu verschieben. Dabei wird auf der konkreten Route (also im Routen-Modell) die Methode `schiebe_hoch` bzw. `schiebe_runter` aufgerufen. Angesteuert werden diese beiden POST-Methoden mit Rauf- bzw. Runter-Pfeilen in der Anzeige der Route.

### Routen-Modell


### Routen-Anzeige
 



