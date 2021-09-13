# Design

Bei dem Design der Anwendung wurde besonders darauf geachtet, dass dieses ansprechend, professionell und einheitlich wirkt.  

## Styles
Da sowohl ein Light als auch ein Dark Mode umgesetzt werden sollte, wurden für beide Modes passende Farbschemen ausgesucht.

### Dark Mode

Der Dark bzw. Night Modes wurde eingebaut, da sich in vorherigen Projekten herausgestellt hat, dass dies eine oft genutzte und gewünschte Funktionalität ist. Zusätzlich bietet diese Individualisierung den Vorteil, dass es die Augen und den Akku schont. Daraus erhoffen wir uns, mehr Nutzer für unsere App begeistern zu können und die Nutzung angenehmer zu gestalten.

Benötigte Datein für den Farbwechsel:
* `attr.xml` - einmal
* `themes.xml` - für beide
* `colors.xml` - für beide

### Attribution

In der `attr.xml` werden alle für die Individualisierung benötigten, zusätzlichen Attribute festgelegt. Diese Attribute benötigen einen Namen, mit welchen dieses referenziert wird und ein Format. Es kann auch andere Werte als "color" annehmen, bspw. boolean oder enum. 

```xml
<resources>
    <declare-styleable name="dark_theme">
        <attr name="background_color" format="color"/>
        <attr name="text_color" format="color"/>
    </declare-styleable>
</resources>
```
### Themes

Damit die Farben des Light Modes mit denen des Dark Modes ersetzt werden können, müssen für beide Modes zugehörige Themes erstellt werden. In diesen `themes.xml` werden den Attributen, vordefinierte Hex-Farbwerte zugeordnet. Hierfür wird eine einfache Referenz auf die Farbressource genutzt. Zusätzlich können hier Styles für verschiedene Elemente definiert werden. Wir haben das genutzt, um die Switches, die Ratingbars und die einzelnen Listen Elemente, einfach zu individualisieren.

Für eine einfache Zuweisung wird die Referenz auf die Ressource und die Referenz auf die Farbe benötigt. Damit die verschiedenen Styles unterschieden werden können, müssen diese ebenfalls eine Bezeichnung bzw. Namen besitzen.

```xml
<style name="nightly" parent="Theme.MaterialComponents.DayNight.NoActionBar">
    ...
    <item name="background_color">@color/surface</item>
    <item name="text_color">@color/white</item>
    ...
</style>

<style name="Switch" parent="Theme.MaterialComponents.DayNight.NoActionBar">
    <item name="colorControlActivated">@color/primaryColor</item>
    <item name="colorSwitchThumbNormal">@color/gray_300</item>
    <item name="android:colorForeground">@color/gray_600</item>
</style>
```

### Farbgebung

Die Farben der Anwendung und die grundlegende Aufteilung basieren auf den Guidlines des Google Matierial Designs. Dort entschieden wir uns für einen türkis als Hauptfarbe für das helle Design und ein violett als Hauptfarbe für das dunkle Design. Neben der primären Farbe wurden auch eine sekundäre Farbe sowie eine Variante der beiden Farben für beide Themes festgelegt. Im Gegensatz zum dunklen Design ist die sekundäre Farbe des hellen Designs die direkte Komplementärfarbe. Das wird genutzt, um den Kontrast zwischen den Akzenten und der Hauptfarbe zu erhöhen.

Für beide Modes wird eine `color.xml` erstellt, in welcher die Farben definiert werden. Hierbei ist zu beachten, dass Elemente die im Dark Mode durch eine andere Farbe ersetzen, die gleiche Benennung haben müssen wie im Light Mode.

```xml    
    <style name="lightly" parent="Theme.MaterialComponents.DayNight.NoActionBar">    
        <item name="colorPrimary">@color/primaryColor</item>
        <item name="colorPrimaryVariant">@color/primaryDarkColor</item>
        <item name="colorOnPrimary">@color/white</item>
        <item name="colorSecondary">@color/primaryComplementary</item>
        <item name="colorSecondaryVariant">@color/primaryComplementaryLight</item>
        <item name="colorOnSecondary">@color/black</item>
        ...
    </style>
```

### Drawables
Ebenfalls wie bei den Themes mussten die Drawables für die richtige farbliche Darstellung zwei Mal vorhanden sein. Hierbei mussten die Farben in den Drawable-XMLs selbst angepasst bzw. referenziert werden. Dabei kann `android:tint` oder `android:fillColor` genutzt werden. Falls beide genutzt werden überschreibt `android:tint` die Farbe.

```xml
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    ...
    android:tint="?attr/colorControlNormal"
    ...>
  <path
      android:fillColor="@android:color/white"
      android:pathData="..."/>
</vector>
```

### Setzen des Dark Modes

Nachdem die Attribute, Farben und Themes gesetzt sind, muss die eigentliche "Logik" implementiert werden. Hierfür wird bei der Erstellung der Activity erst einmal abgefragt, in welchen Modus man sich gerade befindet und setzt dem entsprechend das dazugehörige Theme. Die Änderung des Modus wird mittel eines `OnCheckedChangeListener` eines Switches ausgelöst.

```Kotlin 
    override fun onCreate(savedInstanceState: Bundle?) {
        if (AppCompatDelegate.getDefaultNightMode() == AppCompatDelegate.MODE_NIGHT_YES) setTheme(R.style.nightly)
        else setTheme(R.style.lightly)
        ...
        setupDarkMode()
    }

    private fun setupDarkMode() {
        ...    
        val darkModeSwitch = findViewById<SwitchCompat>(R.id.darkModeSwitch)
        darkModeSwitch.setOnCheckedChangeListener { _, isChecked ->
            if (isChecked) AppCompatDelegate.setDefaultNightMode(AppCompatDelegate.MODE_NIGHT_YES)
            else AppCompatDelegate.setDefaultNightMode(AppCompatDelegate.MODE_NIGHT_NO)
        }

        ...
    }


```

### Vergleich 
Zur Veranschaulichung ein Vergleich der Startseite in Light und Dark Mode.

![App Light Mode](...)
![App Dark Mode](...)

## Schrift

Eine einheitliche Schrift mit festgelegten Größen ist wichtig für das Gesamtbild. 
```xml 
<resources>
    <dimen name="text_margin">16dp</dimen>
    <dimen name="event_type_text_size">10sp</dimen>
    <dimen name="event_time_text_size">10sp</dimen>
</resources>
```

## Resourcen 
* [Darkmode](https://material.io/design/color/dark-theme.html)
* [Farbgebung](https://material.io/design/color/the-color-system.html#color-usage-and-palettes)
* [Schrift](https://material.io/design/typography/the-type-system.html#type-scale)