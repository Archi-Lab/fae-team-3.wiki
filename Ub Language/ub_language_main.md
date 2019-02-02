# Ubiquitous Language

------

**Benachrichtigung**

Das Objekt, das den State einer technischen Benachrichtigung zu jedem Kommunikationskanal, über den eine BP bezüglich einer Notlage benachrichtigt wird, festhält.

------

**Bestätigung (bestätigt)**

Der Vorgang (Zustand) bei dem eine Bezugsperson (Client, die tatsächliche Person) angibt, die Benachrichtigung über eine Notlage erhalten zu haben.

------

**Ablehnung (abgelehnt)**

Der Vorgang (Zustand) bei dem eine Bezugsperson (Client, die tatsächliche Person) angibt, die Benachrichtigung über eine Notlage erhalten zu haben, diese aber nicht lösen kann und ablehnt.

------

**Bezugsperson**

*siehe:* BP

------

**BP**

(kurz für: Bezugsperson) Die Repräsentation einer realen Person (Client) die für eine oder mehrere DVPs, mit einer bestimmten Priorität, verantwortlich sein kann.

------

**Dementiell veränderte Person**

*siehe:* DVP

------

**DVP**

Eine Person, die in eine Notlage geraten kann und auf die sich eine Notlage beziehen kann.

------

**Fachlicher Administrator**

Eine Person, welche die Bezugspersonen nach ihrer Verlässlichkeit bewertet.

------

**FA**

*siehe:* Fachlicher Administrator

------

**Gelöst (gelöst)**

Der Vorgang (Zustand), bei dem eine BP, angibt die Notlage einer DVP aufgelöst zu haben.

------

**Kommunikationskanal**

Eine von einer oder mehreren von der BP gewünschte Übertragungsarten, über die technische Benachrichtigungen an die entsprechende BP gesendet werden können.

------

**Status**

Der Zustand, den eine Notlage haben kann. Dieser kann "offen", "bestätigt" und "gelöst" sein.

------
**MS-...**

Das Präfix "MS-" kennzeichnet einen Bounded Context (Microservice) in Abgrenzung zu eventuell gleich benannten Entitäten oder Value Objects (im Regelfall die Aggregate Roots).

------

**Nachricht**
  
Informationen um eine Notlage zu erzeugen.  
Beinhaltet DVP Id und die Id des Herkunft-Events.  

------

**Notlage**
  
Eine nicht-lebensbedrohliche und nicht-kritische Situation, die aber trotzdem eine Ausnahmesituation ist, in der sich eine DVP befindet.

------

**Priorität**

Die Wichtigkeit, aus der die Reihenfolge erkannt wird, in der die einer DVP zugehörigen BPs benachrichtigt werden.

------

**Technische Benachrichtigung**

Die technische Instanz einer Benachrichtigung, die an den Client(BP) gesendet wird.

------

**Verfügbarkeit**

Die Zeiträume, in denen eine BP während der Notlage einer DVP benachrichtigt werden kann.

------

**Zuverlässigkeit**

Die Zuverlässigkeit zeigt an, wie oft eine BP die Notlage angenommen und gelöst, bzw. nicht gelöst hat.

------

## Services

------

**MS-Notlage**

Der Microservice, der für die Notlagen und Notlagen-Events zuständig ist.

------

**MS-FachlicherAdministrator**

Der Microservice, der dem FA die Möglichkeit bietet, die Zuverlässigkeit einer BP zu kontrollieren.

------

**MS-BP**

Der Microservice, der sich um das Benachrichtigen einer BP kümmert.

------