# Domain Model
## Vorschlag 1

### Notlage - Aggregate
|Daten
|
|
**Daten:**

Notlage (e)
* DVP-ID(v)
* Nachricht(v)

**Zustände:**

* offen
* suche BP
* BP wurde informiert

**API:**

* Lege neue Notlage an
* Get Notlage

### DVP
**Daten:**

* DVP(e)
* DVP-ID(v)
* BP(e)
 * Priorität
 * Verfügbarkeit
 * Kontaktdaten
**Zustände**



## Alter Stand
![](Domain-Model.svg)

## Anmerkungen zum aktuellen Stand
- Das Modell wurde überarbeitet um Microservicegrenzen besser darzustellen

- API wurden Kontexten zugeordnet

## Dateien

(Rechtsklick -> Ziel speichern unter)

[Domain Model (PDF)](Domain-Model.pdf "Domain Model (PDF)")

[Domain Model (ODG)](Domain-Model.odg "Domain Model (ODG)")


