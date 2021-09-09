# Kommunikation mit dem Backend

Die KaufLokal 2.0 App kommuniziert mit einem in Java geschriebenen REST-Backend (siehe [Backend-Wiki](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki)) und tauscht mit diesem Informationen aus oder agiert über dieses mit der Datenbank.

## Data-Transfer-Objects

Der Datenaustausch findet dabei mit sogenannten **"Data-Transfer-Objects"** (kurz **DTOs**) statt. Dabei handelt es sich um ein Design-Pattern in dem die zu übertragenden Daten auf den Frontend-Spezifischen Use-Case zurechtgeschnitten werden bevor sie anschließend als ganzes übertragen werden.

Hierdurch lassen sich die benötigten Daten sehr genau anpassen, wobei gleichzeitig die Gesamtkommunikation beschleunigt wird, da weniger einzelne Anfragen abgeschickt werden müssen.

## Verwendete Technologie

Für die eigentlichen Anfragen wurde das **Volley** Framework verwendet, welches unter anderem auch von der [offiziellen Android Dokumentation](https://developer.android.com/training/volley) vorgeschlagen wird.

Volley hat den Vorteil, dass es eine sehr genaue Kontrolle über die einzelnen Anfragen ermöglicht ohne dabei auf wichtige Features wie Caching von bereits übertragenen Daten zu verzichten.

Der einzige Nachteil von Volley ist, dass es einen gewissen Overhead an Codezeilen pro Ansicht hat, da die Verarbeitung der übertragenen Daten jeweils spezifiziert werden muss.

Sollte diese feine Kontrolle im weiteren Verlauf nicht notwendig sein, könnte theoretisch mit geringem Aufwand zu einem minimalistischeren Framework wie Retrofit gewechselt werden, bei dem die einzelnen Komponenten nach anfänglicher Konfiguration kompakter sind. Notwendig ist ein solcher wechsel jedoch nicht.

Innerhalb der Volley-Komponenten wird zudem die Bibliothek **GSON** Verwendet um die von der REST-API gesendeten JSON-Dateien zurück auf reguläre Klassen abzubilden.