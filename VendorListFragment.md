# Händler-Übersicht

![Bild der Händler-Übersicht](assets/vendorList.png)

Die Händler-Übersicht stellt eines der wichtigsten Elemente der KaufLokal App dar. Auf dieser Übersichtsseite sind alle Händler aufgelistet, die von KaufLokal unterstützt werden. In einer späteren Version könnte diese Liste beispielsweise durch Filter oder weitere Sortierkriterien erweitert werden, um auch eine große Anzahl an Händlern gut darstellen zu können.

## Technische Details

Die Händler-Übersicht stellt ruft zunächst alle Händler vom Backend ab und generiert aus diesen Daten die einzelnen Händlerkarten bzw. das Styling dieser, da die einzelnen Karten durch Logos und Händlerfarben kundenspezifisch angepasst werden können.

## Darstellung der Händler

Die einzelnen Händler werden auf der Übersichtsseite auf zwei Arten dargestellt:

* Als Eintrag in der Listenansicht
* Als Detailansicht des jeweiligen Eintrags

### Listenansicht

Die jeweiligen Listeneinträge wurden so gestaltet, dass möglichst Viele Elemente auf eine Seite passen, man aber bei jedem Eintrag leicht die wichtigsten Informationen erkennen kann.

Diese sind hier:
* Name *oder* Logo des Händlers
* Bewertung des Händlers durch KaufLokal Nutzer
* Die Kategorie der angebotenen Produkte
* Ob der Laden derzeit geöffnet ist
* Die Entfernung des Nutzers zum jeweiligen Händler

Mit diesen Informationen soll einem unentschlossen Nutzer gezeigt werden was sich in seiner direkten Umgebung befindet. Durch den Fokus auf Nähe und Bewertung erhalten auch kleinere Läden eine Chance aufzufallen.

### Detailansicht

Interessiert ein Nutzer sich für einen Händler, kann er diesen antippen um weitere Informationen zu erhalten. Auf der anschließenden Detailansicht werden neben den bisherigen Informationen zusätzlich Bilder des Händlers von beispielsweise Ladenfläche oder Produkten, aber auch genauere Adress und Webseitendaten angezeigt.

Darüber hinaus stehen dem Nutzer ein Route-Button, mit dem eine Navigation über Google-Maps geöffnet werden kann und ein Coupon-Button, mit dem er zu entsprechenden Coupons innerhalb der App geführt wird, zur verfügung. Diese Buttons sind ebenfalls in den Akzentfarben des Händlers eingefärbt um die ein einheitlicheres Design zu erzeugen.

Diese Detailansicht lässt sich selbstverständlich mit einem weiteren Klick auf den Titel wieder einklappen.