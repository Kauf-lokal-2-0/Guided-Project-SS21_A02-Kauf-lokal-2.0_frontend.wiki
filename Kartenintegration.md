_**UPDATE 07.02.2021** Auf dem experimentellen Branch feature_mapIntegration wurde ein erster Ansatz der Kartenintegration implementiert. Für die Dokumentation siehe [[Tab Layout mit Kartenintegration]]_

# Integration einer Karte

Für die Nutzung der Standortdaten und der Erzeugung einer Route zu einem ausgewählten Händler war die Integration einer Karte notwendig. Dafür wurden Google Maps und osmdroid - eine Bibliothek zur Integration von OpenStreetMap in Betracht gezogen.

## osmdroid (OpenStreetMap)

OpenstreetMap ist ein Open Source Projekt, das zum Ziel hat eine frei verfügbare Weltkarte zu schaffen. Dafür werden weltweit Daten über Straßen, Eisenbahnen, Flüsse, Wälder, Häuser und vieles mehr gesammelt (vgl. [OpenStreetMap](https://www.openstreetmap.de/index.html)).\
Anbei der Link zur osmdroid Seite, die zur Integration in Android-Anwendungen gedacht ist: [osmdroid GitHub](https://osmdroid.github.io/osmdroid/).

Die Verwendung dieser Kartenintegration hätte grundsätzlich gut funktioniert, insbesondere da es sich, wie eben erwähnt, um ein Open Source Projekt handelt und somit alles frei nutzbar ist. Jedoch stellte die Implementierung einige Probleme dar. So sind beispielsweise die relevanten Informationen verteilt auf verschiedenen Seiten. Auf der bereits verlinkten Seite wird zum Beispiel die Version 6.1.0 als aktuelle Version dargestellt, wohingegen auf [GitHub](https://github.com/osmdroid/osmdroid) die Version 6.1.11 nutzbar ist.\
Bei der Implementierung kam es zudem zu vielen Fehlern zum Beispiel durch deprecated Code. Die Dokumentation ist leider ebenfalls nicht hilfreich gewesen, da die Beispiele überwiegend in Java und anhand von Activities zur Verfügung gestellt wurden. Programmiert wurde jedoch in der Programmiersprache Kotlin und die Architektur baut auf Fragmenten statt Activities auf. Auch Entwickler-Foren wie Stackoverflow konnten nach langer Recherche keine Abhilfe schaffen. Schließlich wurde sich, auch auf Rat von Herrn Petersen - einem wissenschaftlichen Mitarbeiter der TH Köln, gegen die Nutzung von osmdroid entschieden.

## Google Maps

Auf Google Maps sollte anfangs verzichtet werden, da bevorzugt Open Source genutzt werden sollte. Jedoch konnte keine gut funktionierende Alternative gefunden werden.

Für die Integration muss ein Verrechnungskonto erstellt und die Abrechnung aktiviert werden. Die Preise ergeben sich je nach Nutzung. Das Preismodell nennt Google "Pay as you go". Die Konditionen sind folgend abgebildet.

[[assets/Maps_Kosten.png]]

Demnach wäre der bloße Aufruf der Karte kostenlos. Daher erschließt sich der Sinn eines Verrechnungskontos an der Stelle nicht. Ergänzend muss zur Nutzung bei allen Anfragen ein API-Schlüssel verwendet werden. Aufgrund von Zeitmangel wurde sich vorerst dagegen entschieden Google Maps "direkt" in der App zu integrieren.\
Stattdessen wurde sich dazu entschieden die Intent-Funktionalität zu Nutzen, um Maps außerhalb der App zu öffnen. Auf diese Weise wird Google Maps mit den vorhandenen Händler-Daten (Adresse und Name) geöffnet, sofern es auf dem Gerät installiert ist. Andernfalls wird der Browser geöffnet und Google Maps darüber aufgerufen und verwendet.

Der Code zum Aufruf wird folgend dargestellt.

<pre><code>holder.routeButton.setOnClickListener {
    val gmmIntentUri = Uri.parse("geo:0,0?q=${vendor.name} ${vendor.address.zipCode} ${vendor.address.place} ${vendor.address.street} 
    ${vendor.address.houseNr}")
    val mapIntent: Intent = Intent(Intent.ACTION_VIEW, gmmIntentUri)
    mapIntent.setPackage("com.google.android.apps.maps")
    holder.routeButton.context.startActivity(mapIntent)
}</code></pre>

Der Aufruf innerhalb der App wird folgend animiert angezeigt.

[[assets/VendorList_Route.gif|width=300px]]

Die Dokumentation zu Intents kann [hier](https://developer.android.com/reference/kotlin/android/content/Intent) aufgerufen werden.

Eine direkte Integration in der App ist geplant, siehe auch [[Zukunftsideen]].

>Links zur Integration von Google Maps und den Konditionen zur Verwendung\
[Google Maps Integration](https://developers.google.com/maps/documentation/android-sdk/start)\
[Nutzung und Abrechnung](https://developers.google.com/maps/documentation/android-sdk/usage-and-billing)