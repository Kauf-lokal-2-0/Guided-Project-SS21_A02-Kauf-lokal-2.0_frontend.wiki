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
* Bei Veränderungen durch Händler (Adresse, Öffnungszeiten, usw.) soll im Backend ein Trigger ein neues Update-Ereignis erzeugt werden
* Formatierungsmöglichkeiten der Message-Events

## Wünschenswerte Funktionen anhand der Usertests

* Ein Bereich für alle favorisierten Elemente
* Ladenübersicht als eine Mapansicht wäre nützlich
* Sehr guter Notificationfilter. Je mehr Individualisierbarkeit desto besser.
* Eine Funktion fürs einlesen eigener Coupons. Dazu gehören unter anderem Geschenkgutscheine.
* Eine extra Seite für Angebote. Ähnlich wie die Couponübersicht.
* Eine Rewardübersicht und eine Übersicht über Belohnung bei einem Levelaufstieg
