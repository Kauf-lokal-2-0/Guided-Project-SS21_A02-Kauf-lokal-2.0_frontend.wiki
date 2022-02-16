_**HINWEIS:** Die nachfolgenden Informationen beziehen sich auf die Änderungen auf dem experimentellen Branch feature_mapIntegration (Stand 07.02.2022)._

# Tab-Layout

Für das Tab-Layout wurde sich entschieden, da auf diese Art und Weise die Händlerübersicht thematisch zusammengefasst werden kann. Bei dem Design wurde sich an dem erstellten [[Prototyp]]en orientiert.

Die nachfolgende Animation zeigt die neu angelegte Navigation mit dem Tab-Layout in der Händleransicht.

[[assets/tabLayout.gif|width=300px]]

## Technische Details

Für die Implementierung wurde sich an der offiziellen Dokumentation orientiert (siehe [developer.android.com](https://developer.android.com/reference/com/google/android/material/tabs/TabLayout) und [material.io](https://material.io/components/tabs/android#using-tabs)). Die Tabs werden mithilfe eines TabLayouts realisiert. Damit die Tabs dynamisch erweiterbar und scrollable sind, wurde das TabLayout mit einem ViewPager kombiniert. Zusätzlich wird demnach ein Adapter benötigt, damit die Anzahl der Tabs durch die Anzahl der hinterlegten Fragmente bestimmt werden kann. Dadurch kann im VendorTabFragment mit nur einer Codezeile ein Tab angelegt werden:

```kotlin
tabVendorListMapAdapter.addFragment(VendorListFragment(), getString(R.string.tab_list))
```


# Kartenintegration

In dem Tab "Map" wird die Google Maps Karte integriert. Es wurde sich gegen eine OpenSource (siehe [[Kartenintegration]]) entschieden, da die native Google Integration besser unterstützt und [dokumentiert](https://developers.google.com/maps/documentation/android-sdk/start) ist.

## Technische Details

Damit die Kartenintegration funktionstüchtig ist, müssen zusätzliche Dependencies hinzugefügt werden. Eine ausführliche Dokumentation zu den konkreten Schritten ist bei den [offiziellen Google Dokumentationen](https://developers.google.com/maps/documentation/android-sdk/start) zu finden.

### Dependencies

Zunächst müssen mithilfe des SDK-Managers von Android Studio die Google Play Services ausgewählt und heruntergeladen werden.

[[assets/sdkManager.png|width=600px]]

Dann wird in der Gradle Build-Datei des Moduls die Dependency ```com.google.android.gms:play-services-maps:18.0.2``` hinzugefügt.
Die letzte benötigte Abhängigkeit ist der API-Key für die Google Map Zugriffe. Aus Sicherheitsgründen wird der Klartext-Schlüssel in die ```local.properties``` Datei ausgelagert. Diese Datei **darf nicht** von Git getrackt werden und verbleibt lokal zum Testen! 

[[assets/localProperties.png|width=600px]]

Damit das [AndroidManifest.xml](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/AndroidManifest.xml) auf den hinterlegten Key zugreifen kann, ist folgender Abschnitt in der Modul Build-Gradle Datei im ```android```-Tag hinterlegt:

```gradle
defaultConfig {
   Properties properties = new Properties()
   properties.load(project.rootProject.file('local.properties').newDataInputStream())
   manifestPlaceholders = [mapApiKey: "${properties.getProperty('map.api.key')}"]
}
```

Die Referenz auf die Variable, die den Key speichert, wird anschließend wie folgt im [AndroidManifest.xml](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/AndroidManifest.xml) angelegt.

```xml
<meta-data
  android:name="com.google.android.geo.API_KEY"
  android:value="${mapApiKey}"/>
```

**Hinweis:** Für den API-Key bitte an die Projektleitung wenden ([dietlind.zuehlke@th-koeln.de](mailto:dietlind.zuehlke@th-koeln.de)).

### Fragment

Bisher wird die Karte im VendorMapFragment aufgebaut:

```kotlin
val location = LatLng(51.0266668, 7.569283)

googleMap.addMarker(MarkerOptions().position(location).title("Marker in Sydney"))
googleMap.moveCamera(CameraUpdateFactory.zoomTo(18F))
googleMap.moveCamera(CameraUpdateFactory.newLatLng(location))
```

Um den Marker zu setzen wird ein Callback verwendet, der ausgeführt wird, sobald die Karte aufgebaut wurde. ```addMarker``` erlaubt das Setzen eines Markers mithilfe von Koordinaten. Zusätzlich kann ein String hinterlegt werden, der angezeigt wird, sobald der Marker angeklickt wird. Damit dieser Marker in einer angemessenen Entfernung angezeigt und zentriert wird, wird die Methode ```moveCamera``` angewendet. Bisher wird lediglich Gummersbach angezeigt, dazu wurden Längen- und Breitengrad statisch hinterlegt. Ein dynamischer Lösungsansatz wird unter [[Zukunftsideen]] vorgeschlagen. 

### Layoutdatei

Die Layout-Datei setzt sich zusammen aus einer Fragment-Container-View. In diese wird die Google Maps Karte zur Laufzeit geladen.