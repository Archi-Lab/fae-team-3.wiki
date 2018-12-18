# Events

![](Grafik-Events.jpg)

![](Grafik-Events-2.jpg)

------
    
1. externes Event -> neue Notlage  
2. BP und N holen sich die infos
3. Suchen und informieren von BPs sende Benachrichtigungen
4. Benachrichtigung angenommen 
5. event -> Notlage angenommen
6. N holt sich infos aus dem Stream
7. Notlage gelöst über die API
8. event -> Notlage gelöst  
  
α: event-> BP Verfügbarkeit geändert  
β: event, extern -> neue Informationen  



## Externe Events

------

### MS-Notlage

------

**Notlage liegt vor**

Event wird von externen Domänen generiert und informiert darüber, dass eine Notlage vorliegt, über die eine
Bezugsperson informiert werden muss.  
Oder als Rest API call. Zum erzeugen.(POST)

------

### MS-BP

------

**Bezugsperson verändert**

Event informiert über geänderte Daten zu einer Bezugsperson, wird von externen Domänen generiert. Falls die Änderungen
für unsere Domäne von Interesse sind für unsere Domäne relevant.

------

## Interne Events

------

### MS-BP

______

**Benachrichtigung wurde gelesen**

Internes Event, zugestellte Benachrichtigung wurde von BP gelesen. Timeout für Reaktion auf Benachrichtigung
beginnt.
Vermutlich für externe Domänen nicht von Interesse.

------

**Timeout: Benachrichtigung gelesen**

Internes Event das auftritt, wenn eine Benachrichtigung über eine Notlage von einer BP nicht innerhalb der
vorgegebenen Zeit gelesen wurde.

------

**Benachrichtigung über Notlage abgelehnt**

Internes Event welches angibt, ob die Bearbeitung einer Notlage durch eine benachrichtigte BP abgelehnt wurde.

Event zählt als *Bestätigung der Notlage*, d. h. es stopp den Timeout.

------

**Benachrichtigung über Notlage angenommen**

Internes Event welches angibt, dass eine BP die über die Notlage benachrichtigt wurde diese nun bearbeitet.
Es werden keine weiteren BP mehr informiert.
Möglicherweise interessant für externe Domänen.

Event zählt als *Bestätigung der Notlage*, d. h. es stopp den Timeout.

------

**Timeout: Bestätigung der Notlage**

Ein internes Event, dass ausgelöst wird, falls eine benachrichtigte BP nicht innerhalb der vorgegebenen Zeit nach
dem Event *Benachrichtigung wurde gelesen* aktiv auf die Notlage reagiert hat.

------

### MS-Notlage

------

**Notlage gelöst**

Event wird durch unsere Domäne ausgelöst und signalisiert, dass eine Notlage durch eine BP behoben wurde.
Event möglicherweise auch von Interesse für externe Domänen.

------

