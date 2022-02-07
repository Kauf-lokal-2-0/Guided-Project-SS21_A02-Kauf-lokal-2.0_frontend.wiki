_**HINWEIS:** Die nachfolgenden Informationen beziehen sich auf die Änderungen auf dem experimentellen Branch feature_mapIntegration (Stand 07.02.2021)._

# Tab-Layout

Für das Tab-Layout wurde sich entschieden, da auf diese Art und Weise die Händlerübersicht thematisch zusammengefasst werden kann. Bei dem Design wurde sich an dem erstellten [[Prototyp]]en orientiert.

Die nachfolgende Animation zeigt die neu angelegte Navigation mit dem Tab-Layout in der Händleransicht.

[[assets/tabLayout.gif|width=300px]]

## Technische Details

# Kartenintegration

In dem Tab "Map" wird die Google Maps Karte integriert. Es wurde sich gegen eine OpenSource (siehe [[Kartenintegration]]) entschieden, da die native Google Integration besser unterstützt und [dokumentiert](https://developers.google.com/maps/documentation/android-sdk/start) ist.

## Technische Details

Damit die Kartenintegration funktionstüchtig sind, müssen zusätzliche Dependencies hinzugefügt werden. Eine ausführliche Dokumentation zu den konkreten Schritten ist bei den [offiziellen Google Dokumentationen](https://developers.google.com/maps/documentation/android-sdk/start) zu finden. 

Zunächst müssen mithilfe des SDK-Managers von Android Studio die Google Play Services ausgewählt und heruntergeladen werden.

[[assets/sdkManager.png|width=600px]]

Dann wird in der Gradle Build-Datei des Moduls die Dependency ```com.google.android.gms:play-services-maps:18.0.2``` hinzugefügt.
Die letzte benötigte Abhängigkeit ist der API-Key für die Google Map Zugriffe. Aus Sicherheitsgründen wird der Klartext-Schlüssel in die ```local.properties``` Datei ausgelagert. Diese Datei **darf nicht** von Git getrackt werden und verbleibt lokal zum Testen! 

[[assets/localProperties.png|width=600px]]

Damit das [AndroidManifest.xml](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/AndroidManifest.xml) auf den hinterlegten Key zugreifen kann, ist folgender Abschnitt in der Modul Build-Gradle Datei im ```android```-Tag hinterlegt:

```xml
defaultConfig {
        Properties properties = new Properties()

        properties.load(project.rootProject.file('local.properties').newDataInputStream())
        manifestPlaceholders = [mapApiKey: "${properties.getProperty('map.api.key')}"]
}
```
 


