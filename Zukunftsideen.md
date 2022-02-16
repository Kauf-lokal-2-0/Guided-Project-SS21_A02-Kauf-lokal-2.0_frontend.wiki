## Zukunftsideen durch das "KaufLokal" 2.0 Team 

* Zentralisierung der Requests
* Usermanagement
* dynamischere UI
* Gamification Elemente
* Händlerlogin
* Angebotsbereich ausbauen
* Eventbereich ausbauen 
* Architekturdesign nach [Android Developer Guide](https://developer.android.com/jetpack/guide)
* Daten im Cache zwischenspeichern
* Integration von Maps (aktuelle Position, Karte, interne Routen, etc.): **UPDATE 07.02.2022:** 
   * Umsetzung des ViewModel-Konzepts auch für die umgesetzte Karte
   * Implementierung einer dynamischen Anzeige der Marker. Dafür
      * müssen entweder die Koordinaten der Händler im Backend hinterlegt werden
      * oder aber die Adressen mithilfe des [Geocoder](https://developer.android.com/reference/android/location/Geocoder)s konvertiert werden,
      * auch könnte die [Google Places API](https://developers.google.com/maps/documentation/places/web-service/overview) verwendet werden, um auf die bei Google Maps hinterlegten Places zuzugreifen
   * Idee für die dynamische Anzeige
      1. Das Backend wird mit einer der zuvor aufgezeigten Lösungsansätzen angefragt
      2. Das Array an Händlerstandorten wird durchiteriert
      3. Für jeden Standort wird ein Marker erzeugt
      4. Der Name des Händlers wird als Titel des Markers gesetzt
    * Weitere Ideen:
      * Wenn die DetailView eines Händlers in der Listenansicht offen ist und der User zur Kartenansicht wechselt, ist der entsprechende Marker zentriert
      * Der aktuelle Standort wird in der Kartenansicht in einer anderen Farbe angezeigt
      * Wird ein Marker angeklickt, wird eine Route ausgehend vom aktuellen Standort erstellt und angezeigt (z.B. mithilfe der [Directions API](https://developers.google.com/maps/documentation/directions/overview)) 
* Bei Veränderungen durch Händler (Adresse, Öffnungszeiten, usw.) soll im Backend ein Trigger ein neues Update-Ereignis erzeugt werden
* Formatierungsmöglichkeiten der Message-Events

## Wünschenswerte Funktionen anhand der Usertests

* Ein Bereich für alle favorisierten Elemente
* Ladenübersicht als eine Mapansicht wäre nützlich
* Sehr guter Notificationfilter. Je mehr Individualisierbarkeit desto besser.
* Eine Funktion fürs einlesen eigener Coupons. Dazu gehören unter anderem Geschenkgutscheine.
* Eine extra Seite für Angebote. Ähnlich wie die Couponübersicht.
* Eine Rewardübersicht und eine Übersicht über Belohnung bei einem Levelaufstieg
