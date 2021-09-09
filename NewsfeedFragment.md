## Inhaltlich

![Picture of the newsfeed](assets/Screenshot_Newsfeed.png|width=300px)
[[assets/Screenshot_Newsfeed.png|width=300px]]

Der Newsfeed ist eine Übersicht, die den Anwender darüber informiert, welche Änderungen im System vorgefallen sind. Dabei sind die Einträge in chronologischer Reihenfolge aufgelistet (Neuestes Ereignis zuerst).
Bisherige Ereignisse können sein:

* [Poll](#poll)
* [Coupon](#coupon)
* [Update](#update)
* [Message](#message)

## Technisch

Der Newsfeed fragt alle Events aus dem Backend ([Kommunikation mit dem Backend](Kommunikation-Backend.md)) an und stellt sie visuell dar. Um die Abfrage und Verarbeitung der Backend-Daten zu vereinfachen, wurde die Logik hier zweigeteilt. Das nachfolgende Schaubild zeigt die verschiedenen Objekte und ihre Beziehung untereinander.

```plantuml
@startuml
object Event {
  id: UUID
  eventTypes: EventTypes
  refID: UUID
  vendorID: UUID
  created: Date
}
object Poll {
  id: UUID
  title: String
  vendorId: String
  totalAmountVoters: Int
  votingOptions: List<VotingOption>
}
object Coupon {
  id: UUID
  name: String
  description: String
  couponCode: Int
  expiryDate: Date
  value: Float
  created: Date
}
object Update
object Message {
  id: UUID
  message: String
  created: Date
  imageURL: String
  title: String
  vendorId: String
}

Event <|-- Poll
Event <|-- Coupon
Event <|-- Update
Event <|-- Message
@enduml

```

> Für die Umsetzung der Events im Backend siehe: [Backend-Wiki](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki/Technisch)

Auf diese Weise ist es möglich für die übersichtliche Übersicht aller Events zunächst nur die Events aus dem Backend anzufragen. Nachdem die [RecyclerView](TODO: page where?) aufgebaut ist, kann der Anwender alle Elemente, bis auf das [Update](#update) anklicken. Je nachdem welches Event angeklickt wird, das entsprechende Fragment (MessageFragment oder PollFragment) geöffnet. Dabei wird jedes mal die Eventinstanz ([SafeArgs](TODO: page where?)) mitgeschickt. Anhand der ```refID``` ist es anschließend möglich, dass Backend erneut anzufragen. Dieses mal wird jedoch das spezische Eventobjekt (Poll, Coupon, Message) verwendet.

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

![Picture of the PollingFragment](assets/Screenshot_Newsfeed_Polling.png)

Das [Pollobjekt](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/java/com/example/guided_project_ss21_a02_kauf_lokal_20_frontend/model/Poll.kt) setzt sich aus folgenden Attributen zusammen:

* id vom Typ UUID (im Backend generiert)
* title um im [PollFragment](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/java/com/example/guided_project_ss21_a02_kauf_lokal_20_frontend/fragments/PollFragment.kt) einen Titel bzw. eine Überschrift anzeigen zu können
* totalAmountVoters die Gesamtanzahl aller Teilnehmer an der Umfrage (wird im Backend verarbeitet)
* votingOptions: eine Liste vom Typ [VotingOption](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_frontend/blob/master/app/src/main/java/com/example/guided_project_ss21_a02_kauf_lokal_20_frontend/model/VotingOption.kt)
  * die VotingOption repräsentiert die einzelnen Abstimmungsmöglichkeiten einer Umfrage
  * Sie beinhaltet eine ID, einen Titel und die Anzahl der Umfrageteilnehmer, die sich für diese Abstimmungsmöglichkeit entschieden haben

Sobald der User für eine Option abgestimmt hat, wird diese an das Backend geschickt, damit der User der Option zugeordnet und die Summe der Umfrageteilnehmer inkrementiert werden kann. Zusätzlich wird im Frontend ein visuelles Feedback für die Abstimmung angezeigt.
Mithilfe einer ProgressBar wird die prozentuale Verteilung der Abstimmung visuell dargestellt. Diese Veränderung wird mithilfe einer [Animation](Animation.md) ansprechend angezeigt.

![](assets/Newsfeed_Polling.gif)

### Coupon

### Update

### Message
