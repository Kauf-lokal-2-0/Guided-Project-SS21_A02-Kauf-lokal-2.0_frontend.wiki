## Inhaltlich

[[assets/Screenshot_Newsfeed.png|width=300px]]

Der Newsfeed ist eine Übersicht, die den Anwender darüber informiert, welche Änderungen im System vorgefallen sind. Dabei sind die Einträge in chronologischer Reihenfolge aufgelistet (Neuestes Ereignis zuerst).
Bisherige Ereignisse können sein:

* [Poll](#poll)
* [Coupon](#coupon)
* [Update](#update)
* [Message](#message)

## Technisch

Der Newsfeed fragt alle Events aus dem Backend ([Kommunikation mit dem Backend](Kommunikation-Backend.md)) an und stellt sie visuell dar. Um die Abfrage und Verarbeitung der Backend-Daten zu vereinfachen, wurde die Logik hier zweigeteilt. Das nachfolgende Schaubild zeigt die verschiedenen Objekte und ihre Beziehung untereinander.

![](assets/EventsDiagram.png)

> Für die Umsetzung der Events im Backend siehe: [Backend-Wiki](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki/Technisch)

Auf diese Weise ist es möglich für die übersichtliche Übersicht aller Events zunächst nur die Events aus dem Backend anzufragen. Nachdem die [RecyclerView](TODO:) aufgebaut ist, kann der Anwender alle Elemente, bis auf das [Update](#update) anklicken. Je nachdem welches Event angeklickt wird, das entsprechende Fragment (MessageFragment oder PollFragment) geöffnet. Dabei wird jedes mal die Eventinstanz ([SafeArgs](Navigation.md#safeargs)) mitgeschickt. Anhand der ```refID``` ist es anschließend möglich, dass Backend erneut anzufragen. Dieses mal wird jedoch das spezische Eventobjekt (Poll, Coupon, Message) verwendet.

### Event

Das [Event](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/java/com/example/guided_project_ss21_a02_kauf_lokal_20_frontend/model/Event.kt) setzt sich aus folgenden Attributen zusammen:

* id vom Typ UUID (im Backend generiert)
* eventTypes
  * vom Typ [EventTypes](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/java/com/example/guided_project_ss21_a02_kauf_lokal_20_frontend/model/EventTypes.kt)
  * eine Enum Klasse, um mögliche Eventtypen festzuhalten. Dadurch sind die Bezeichnugen zentral aufgeführt, es ist einfacher sie zu verwalten und auch zu verarbeiten
* refID als Referenz des zugehörigen Eventtyps
* vendorID als Referenz zum Ersteller des Events
* created als Datum, um beispielsweise die Events chronologisch zu sortieren

### Poll

[[assets/Screenshot_Newsfeed_Polling.png|width=300px]]

Das [Pollobjekt](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/java/com/example/guided_project_ss21_a02_kauf_lokal_20_frontend/model/Poll.kt) setzt sich aus folgenden Attributen zusammen:

* id vom Typ UUID (im Backend generiert)
* title um im [PollFragment](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/java/com/example/guided_project_ss21_a02_kauf_lokal_20_frontend/fragments/PollFragment.kt) einen Titel bzw. eine Überschrift anzeigen zu können
* totalAmountVoters die Gesamtanzahl aller Teilnehmer an der Umfrage (wird im Backend verarbeitet)
* votingOptions: eine Liste vom Typ [VotingOption](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/java/com/example/guided_project_ss21_a02_kauf_lokal_20_frontend/model/VotingOption.kt)
  * die VotingOption repräsentiert die einzelnen Abstimmungsmöglichkeiten einer Umfrage
  * Sie beinhaltet eine ID, einen Titel und die Anzahl der Umfrageteilnehmer, die sich für diese Abstimmungsmöglichkeit entschieden haben

Sobald der User für eine Option abgestimmt hat, wird diese an das Backend geschickt, damit der User der Option zugeordnet und die Summe der Umfrageteilnehmer inkrementiert werden kann. Zusätzlich wird im Frontend ein visuelles Feedback für die Abstimmung angezeigt.
Mithilfe einer ProgressBar wird die prozentuale Verteilung der Abstimmung visuell dargestellt. Diese Veränderung wird mithilfe einer [Animation](Animation.md) ansprechend angezeigt.

[[assets/Newsfeed_Polling.gif|width=300px]]

### Coupon

Das [Couponobjekt](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/java/com/example/guided_project_ss21_a02_kauf_lokal_20_frontend/model/Coupon.kt) setzt sich aus folgenden Attributen zusammen:

* id vom Typ UUID (im Backend generiert)
* name um einen Anzeigenamen für den Coupon zu haben
* description als Beschreibung des Coupons
* couponCode um einen Barcode darzustellen
* expiryDate das Datum nachdem der Coupon seine Gültigkeit verliert
* value der Prozentwert für den Coupon
* created als Erstellungsdatum des Coupons

Da ein Coupon-Ereignis im Newsfeed bedeutet, dass ein Händler einen neuen angelegt hat, wird der Nutzer an das [[CouponFragment]] weitergeleitet. Dabei wird der entsprechende Coupon direkt in der Großansicht angezeigt. Diese Art der Navigation wurde mithilfe des [Navigationsgraphen](Navigation.md) implementiert.

[[assets/Newsfeed_Coupon.gif|width=300px]]

### Update

Das Updateereignis soll ([[Zukunftsideen]]) bei Veränderungen durch Händler (Adresse, Öffnungszeiten, usw.) anzeigen, welche Änderung stattgefunden hat. Da es nur einen informativen Charakter hat, unterscheidet es sich visuell von den anderen Events und lässt keine Interaktion zu.

### Message

Das [Messageobjekt](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/java/com/example/guided_project_ss21_a02_kauf_lokal_20_frontend/model/Message.kt) setzt sich aus folgenden Attributen zusammen:

* id vom Typ UUID (im Backend generiert)
* message der Inhalt der Nachricht
* created als Datum, um beispielsweise die Events chronologisch zu sortieren
* imageURL für das Titelbild des Blogposts
* title für den Titel bzw. die Überschrift eines Blogposts
* vendorID als Referenz zum Ersteller des Events

Durch das Message-Event ist der Händler dazu in der Lage Blogposts zu erstellen.

[[assets/Screenshot_Newsfeed_Message.png|width=300px]]

Dies kann dafür genutzt werden, um für zukünftige Events Werbung zu machen, neue Produkte vorzustellen, usw.