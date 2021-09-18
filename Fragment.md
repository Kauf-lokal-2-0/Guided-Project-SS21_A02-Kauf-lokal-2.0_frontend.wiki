# Fragment

Fragmente wurden für die Erstellung des Layouts anstelle von Activities genutzt. Mittlerweile gilt deren Verwendung als Best Practice, da diese einige wesentliche Vorteile mit sich bringen. Fragments definieren und verwalten ihr eigenes Layout, haben einen eigenen Lebenszyklus (siehe folgenden Abschnitt) und können eigene Eingabeereignisse verarbeiten. Dadurch wird unter anderem Modularität ermöglicht. Zum Beispiel können auf diese Weise Navigationselemente vom eigentlichen Inhalt getrennt werden, was üblicherweise in der App-Entwicklung gemacht wird. Zudem sind Fragments wie­der­ver­wend­bar.\
Grundsätzlich gilt für die Nutzung, dass eine Activity (üblicherweise die MainActivity) als Container dienen muss, welche die Fragments enthält und somit darstellt. Auf diese Weise ist es möglich das Aussehen der Anwendung während der Laufzeit komplett umzugestalten. Dafür kann sowohl auf den Lebenszyklus der Activity als auch der verwendeten Fragments genutzt werden. Dabei ist jedoch zu beachten, dass durch diese Struktur der Lebenszyklus der Activity alle Fragments beeinflusst. So werden beispielsweise alle Fragments pausiert, sobald die zugehörige Activity pausiert wird.

Eine Dokumentation und erste Schritte sind unter dem folgenden Link zu finden: [Fragments](https://developer.android.com/guide/fragments/create)

## Fragment-Lebenszyklus

Jedes Fragment besitzt einen eigenen Lebenszyklus. Abhängig von der Navigation und der Interaktion des Benutzers befindet sich das Fragment in einem bestimmten Zustand. Die Zustände können genutzt werden, um zum Beispiel bestimmte Funktionen zu einem Zeitpunkt durchzuführen, oder Daten zu verwalten.\
Der Lebenszyklus eines Fragments wird folgend dargestellt.

[[https://developer.android.com/images/guide/fragments/fragment-view-lifecycle.png|width=600px]]\
Quelle: https://developer.android.com/images/guide/fragments/fragment-view-lifecycle.png

Der Lebenszyklus einer Activity ist sehr ähnlich und wird daher an dieser Stelle nicht aufgezeigt.\

> Links zur Dokumentation des Lebenszyklus:\
[Fragment](https://developer.android.com/guide/fragments/lifecycle)\
[Activity](https://developer.android.com/guide/components/activities/activity-lifecycle)