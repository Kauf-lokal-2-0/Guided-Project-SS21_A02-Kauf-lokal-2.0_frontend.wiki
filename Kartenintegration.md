# Integration einer Karte

Für die Nutzung der Standortdaten und der Erzeugung einer Route zu einem ausgewählten Händler war die Integration einer Karte notwendig. Dafür wurden Google Maps und osmdroid - eine Bibliothek zur Integration von OpenStreetMap in Betracht gezogen.

## osmdroid (OpenStreetMap)

OpenstreetMap ist ein Open Source Projekt, das zum Ziel hat eine frei verfügbare Weltkarte zu schaffen. Dafür werden weltweit Daten über Straßen, Eisenbahnen, Flüsse, Wälder, Häuser und vieles mehr gesammelt (vgl. [OpenStreetMap](https://www.openstreetmap.de/index.html)).\
Anbei der Link zur osmdroid Seite, die zur Integration in Android-Anwendungen gedacht ist: [osmdroid GitHub](https://osmdroid.github.io/osmdroid/).

Die Verwendung dieser Kartenintegration hätte grundsätzlich gut funktioniert, insbesondere da es sich, wie eben erwähnt, um ein Open Source Projekt handelt und somit alles frei nutzbar ist. Jedoch stellte die Implementierung einige Probleme dar. So sind beispielsweise die relevanten Informationen verteilt auf verschiedenen Seiten. Auf der bereits verlinkten Seite wird zum Beispiel die Version 6.1.0 als aktuelle Version dargestellt, wohingegen auf [GitHub](https://github.com/osmdroid/osmdroid) die Version 6.1.11 nutzbar ist.\
Bei der Implementierung kam es zudem zu vielen Fehlern zum Beispiel durch deprecated Code. Die Dokumentation ist leider ebenfalls nicht hilfreich gewesen, da die Beispiele überwiegend in Java und anhand von Activities zur Verfügung gestellt wurden. Programmiert wurde jedoch in der Programmiersprache Kotlin und die Architektur baut auf Fragmenten statt Activities auf. Auch Entwickler-Foren wie Stackoverflow konnten nach langer Recherche keine Abhilfe schaffen. Schließlich wurde sich, auch auf Rat von Herrn Petersen - einem wissenschaftlichen Mitarbeiter der TH Köln, gegen die Nutzung von osmdroid entschieden.

## Google Maps