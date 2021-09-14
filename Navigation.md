## NavGraph

Mithilfe dieser Komponente ist die Navigation zwischen den verschiedenen Screens der App einfach realisierbar. Innerhalb eines XML-Dokuments lassen sich verschiedene Eigenschaften festlegen. Wie auch beim Layout Designer, können hier entweder visuell mittels verschiedener Schaltflächen oder direkt händisch über die XML-Datei unterschiedliche Einstellungen vorgenommen werden. Der Navigations Editor rendert die XML Datei dann einen Navigationsgraphen.

[[/assets/Screenshot_navgraph.png|width=300px]]

Die in der App verwendeten Fragmente wurden angelegt und mit sogennanten Aktionen verknüpft. Diese Aktionen können wiederum auf bestimmte Interaktionsobjekte des User Interfaces der App gelegt werden. So kann beispielsweise der ```OnClickListener``` die Aktion anwenden. Der Wechsel zu dem neuen Fragment wird dann Android-Intern abgearbeitet und verwaltet. Dies ist möglich, da ein ```Navigation Host``` verwendet wird. Dieser ist ein leerer Container, in welchen das ausgewählte Fragment geladen wird. Da bisher die hauptsächliche Navigation über das Bottom Navigation Menu abläuft, wurden relativ wenige Aktionen definiert.

[[assets/Screenshot_Bottom_Navigation_Menu.png|width=300px]]

Hier ein Auszug für das Newsfeed Fragment aus dem XML:

```xml
<fragment
        android:id="@+id/news"
        android:name="com.example.guided_project_ss21_a02_kauf_lokal_20_frontend.fragments.NewsfeedFragment"
        android:label="Newsfeed"
        tools:layout="@layout/fragment_newsfeed_list">
        <action
            android:id="@+id/action_news_to_couponDetailFragment"
            app:destination="@id/couponDetailFragment" />
        <action
            android:id="@+id/action_news_to_poll"
            app:destination="@id/poll" />
        <action
            android:id="@+id/action_news_to_newsfeedMessage"
            app:destination="@id/newsfeedMessage" />
    </fragment>
```

Das Fragment wird zunächst definiert. Innerhalb des Fragment-Tags werden die Aktionen definiert: Sie bekommen eine ID und das Fragment, das sie aufrufen sollen.

Für eine detailliertere Erläuterung der Navigationskompenente von Android siehe die offizielle Dokumentation: [Navigation Component](https://developer.android.com/guide/navigation/navigation-getting-started)

## SafeArgs

Im [[NewsfeedFragment]] müssen aufgrund des hierarchischen Aufbaus der Events (z.B. Event -> Coupon) mindestens die ```refId``` des Events mitgegeben werden, um im aufzurufenden Fragment dieses weiter zu verarbeiten. Folgend ein entsprechende Ausschnitt aus dem XML des Navigationsgraphen:

```xml
<fragment
        android:id="@+id/couponDetailFragment"
        android:name="com.example.guided_project_ss21_a02_kauf_lokal_20_frontend.fragments.CouponDetailFragment"
        android:label="fragment_coupon_detail"
        tools:layout="@layout/fragment_coupon_detail" >
        <argument
            android:name="Coupon"
            app:argType="com.example.guided_project_ss21_a02_kauf_lokal_20_frontend.model.Coupon" />
    </fragment>
```

Zu sehen ist der Tag

```xml
<argument>
```

Dieser definiert die Eigenschaften des zu übermittelnden Wertes. Die Einstellungen lassen sich auch über das visuelle Interface des Navigationseditors setzen:

[[assets/Screenshot_settings_nav_graph.png|width=300px]]

In diesem Fall wird ein Coupon an das [CouponDetailFragment](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/java/com/example/guided_project_ss21_a02_kauf_lokal_20_frontend/fragments/CouponDetailFragment.kt) übergeben, damit er in der Detailansicht angezeigt werden kann.

Das Safe Args Plugin muss extra eingebunden werden und sorgt dafür, dass für jede definierte Aktion zugehörige Klassen und Methoden erzeugt werden. Auf diese Art und Weise ist es möglich folgenden Codebaustein zu verwenden

```kotlin
val action = NewsfeedFragmentDirections.actionNewsToCouponDetailFragment(coupon)
it.findNavController().navigate(action)
```

Zuerst wird im Code eine Variable action angelegt. Diese enthält die Methode ```actionNewsToCouponDetailFragment``` der Klasse ```NewsfeedFragmentDirections```. Beides wurde von dem Safe Args Plugin generiert. Diese Aktion kann anschließend dem NavController übergeben werden. Mit nur diesen zwei Zeilen Code wird das Zielfragment geöffnet und die Couponinstanz übergeben.

Für eine detailliertere Erläuterung des Safe Args plugins von Android siehe die offizielle Dokumentation: [Safe Args](https://developer.android.com/guide/navigation/navigation-getting-started#ensure_type-safety_by_using_safe_args)