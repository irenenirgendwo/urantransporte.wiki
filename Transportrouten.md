# Routen

Transportrouten bestehen aus einer Liste von Orten, die in einer bestimmten Reihenfolge abgefahren werden. Damit sollen Transportwege abgebildet werden, die öfter genommen werden. Routen sollen so angelegt werden, dass jeweils ein Transportabschnitt einer Route zugeordnet werden kann, Beispiel ist ein Zugtransport von Maschen nach Hagen-Vorhalle. Darüber können für einen bestimmten Ort leichter die Transporte gefunden werden, die vermutlich durch diesen Ort gefahren sind, wenn er auf einer bestimmten, sich wiederholenden Route liegt und es müssen nicht für jeden Transport alle Durchfahrtsorte angegeben werden. 

### Durchfahrtsorte
Jede Route besteht aus einer Ansammlung von Durchfahrtsorten. Die Durchfahrtsort-Tabelle stellt die Verknüpfungstabelle zwischen Route und Ort dar. Zusätzlich zu Orts- und Routenverknüpfung wird hier eine "reihung" gespeichert, welche die Reihenfolge der Orte auf der Route bestimmt. Bei einer Route beginnt stets die Reihung mit 1 und es folgen weitere darauffolgende Zahlen. Jeder Ort kann nur einmal als Durchfahrtsort einer Route angelegt werden.

Das Durchfahrtsort-Modell ist relativ langweilig, es sorgt nur mit verschiedenen validations dafür, dass die Reihung auf der Route eingehalten wird. 

Im DurchfahrtsorteController gibt es die Methoden `new`, `create` und `destroy` zum Anlegen und Löschen eines Durchfahrtsorts - auf Methoden zum Editieren wurde wegen der Einfachheit des Durchfahrtsort-Anlegens verzichtet. Dabei wird das new-Formular über die Anzeige einer ausgewählten Route ansteuerbar, die Route ist also bereits festgelegt. Beim Anlegen muss neben dem Ort dann also nur noch der Index angegeben werden, wo der Ort eingefügt werden soll.
Mit den Methoden `schiebe_hoch` und `schiebe_runter` ist es möglich einen Durchfahrtsort innerhalb einer Route zu verschieben. Dabei wird auf der konkreten Route (also im Routen-Modell) die Methode `schiebe_hoch` bzw. `schiebe_runter` aufgerufen. Angesteuert werden diese beiden POST-Methoden mit Rauf- bzw. Runter-Pfeilen in der Anzeige der Route.

### Route-Modell

Das Route-Modell selber ist interessanter als das der Durchfahrtsorte. Hier sind die wesentlichen inhaltlichen Funktionalitäten zu Routen implementiert, gerade um die Durchfahrtsorte an der richtigen Stelle einzufügen, zu verschieben oder zu löschen. Die wichtigsten Methoden werden im Folgenden vorgestellt.
* `ordered_orte`: Gibt eine nach Reihenfolge in der Route sortierte Liste der angefahrenen Orte zurück
* `get_strecken`: Gibt eine Liste der Strecken zurück. Diese wird für die Kartendarstellung sowohl bei der Route direkt als auch bei den [Transport-Anzeige-Blättern](https://github.com/irenenirgendwo/urantransporte/wiki/Dokumentation---Transporte#transportecontroller-und--views) benötigt.
* `includes_ort?`: Stellt fest, ob ein bestimmter Ort in der Route enthalten ist
* `schiebe_hoch(durchfahrtsort)` und `schiebe_runter(durchfahrtsort)`: Verschiebt einen Durchfahrtsort auf der Route in der Reihenfolge einen hoch oder einen runter. Wird vom `DurchfahrtsorteController` benutzt.
* `decrease_indizes(ab_reihung)` wird benötigt beim Löschen eines Durchfahrtsortes im `DurchfahrtsorteController`, da dann die Reihungsnummern der darauffolgenden Durchfahrtsorte angepasst (runtergezählt) werden müssen.
* `erhoehe_durchfahrtsort_indizes(ab_reihung)` wird benötigt um einen neuen Durchfahrtsort an der richtigen Stelle einzufügen (benötigt von der `create`-Methode im `DurchfahrtsorteController`). Alle darauf folgenden Reihungsnummern müssen dann nämlich erhöht werden.

### Routen-Anzeige

Der RoutenController ist nicht besonders spannend. Beim Anlegen der Route wird lediglich ein Name für die Route verlangt, die Durchfahrtsorte können später über die Routen-Anzeige eingegeben werden. Dementsprechend standarisiert und einfach sind die `new`, `create`, `edit`, `update` und `destroy`-Methoden sowie die zugehörigen Views. 

Mit der `index`-Methode und entsprechendem View wird eine einfach Tabelle aller Routen angezeigt. 

Mit der `show`-Methode wird die Route inklusive aller angegebenen Durchfahrtsorte in der richtigen Reihenfolge angezeigt. Auf einer Karte wird die Strecke der Route anschaulich dargestellt. Diese Anzeige dient jedoch gleichzeitig zur Veränderung der Route: Von hier ist es möglich, einen neuen Durchfahrtsort anzulegen, direkt über die Tabelle Durchfahrtsorte zu löschen oder zu verschieben in der Reihenfolge. Dabei wird der `DurchfahrtsorteController` angesprochen. Das entsprende View-Partial zur Anzeige der Durchfahrtsorte _durchfahrtsorte_auflistung.html.erb findet sich deshalb in den Views zu den Durchfahrtsorten.
Unten auf der Seite werden zur Information noch alle Transporte angezeigt, die dieser Route zugeordnet wurden. Dabei ist es nicht erlaubt, Start- und Endorte von Routen, die bereits Transportabschnitten zugeordnet sind zu verändern.

Mit der `show`- und `get_end_orte`-Methode, wenn sie im json-Format aufgerufen werden statt im html-Format lassen sich mit den entsprechenden json.jbuilder-Views die Orte und Strecken der Route ausgeben. Dies wird benutzt, um bei der [Transportanzeige](https://github.com/irenenirgendwo/urantransporte/wiki/Dokumentation---Transporte#transportecontroller-und--views) in der Grafik auch eine grafische Darstellung einer einem Transportabschnitt des Transports zugeordnete Route darzustellen. 