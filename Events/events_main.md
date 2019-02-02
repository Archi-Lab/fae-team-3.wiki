# Events  

### Erzeugte Events:  
Notlage  
Kafka Topic: Notlage.t  
origin kann "ungewöhnliche Route" und "ungewöhnliches Verhalten" sein.    


```json
{  
  "notlageId":1,  
  "dvp":
      {"dvpID":1442},  
  "status":"IN_BEARBEITUNG",  
  "origin":"ungewöhnliches Verhalten",  
  "idOrigin":"4",  
  "geloest":false,  
  "bestaetigt":false,  
  "extraData":
      {"data":"zusatz Info"},  
  "offen":true,  
  "notlageBestaetigung":
      {"istBestaetigt":false,"notlageBestaetigungid":null},  
  "notlageLoesung":
      {"istGeloest":false,"notlageLoesungid":null}  
}  
```




BP Verfügbarkeit:  
Kafka Topic: BPMeta.t  


Dies hier sit nur das grobe Konzept, was auf dem Kafka Topik gepostet werden soll.  

bp_id  
bp_id_ext  
kontaktdaten  
anwesenheitList  
kommunikationskanalList  

  

### Kafka Event Struktur  

![](Grafik-Events.png)

![](Grafik-Events-2.jpg)

![](Grafk-Events-19-02-02.png)

------

## Externe Events

------

### Stream: Ungewöhnliches Verhalten

------

**Ungewöhnliches Verhalten liegt vor**

Event wird von externen Domänen generiert und informiert darüber, dass sich eine DVP ungewöhnlich verhält.
Daraus bildet der MS-Notlage eine Notlage, über die BPs informiert werden sollen.

------

### Stream: Ungewöhnlicher Ort

------

**DVP befindet sich an ungewöhnlichem Ort**

Event wird von externen Domänen generiert und informiert darüber, dass sich eine DVP an einem für sie ungewöhnlichen Ort befindet.
Daraus bildet der MS-Notlage eine Notlage, über die BPs informiert werden sollen.

------

### Stream: BP Core Daten

------

**Bezugsperson verändert**

Event informiert über geänderte Daten zu einer Bezugsperson, wird von externen Domänen generiert.
Der MS-FA prüft, ob Informationen des Events relevant sind.

------

## Interne Events

------

### MS-Notlage

------

**Notlage wurde angelegt**

MS-Notlage generiert eine Notlage und teilt diese über den Notlage Event-Stream.
MS-BP lauscht darauf und benachrichtigt die entsprechenden Bezugspersonen über die Notlage.
Dieses Event wird auch für Änderungen an der Notlage genutzt.

------

### MS-Bezugsperson / MS-BP

------

**Bezugsperson Meta Daten haben sich geändert**

MS-BP generiert bei Änderung an einer Bezugsperson ein Event, auf das der MS-FA lauscht.

------

**API-CALL: Bezugsperson hat eine Notlage in der echten Welt gelöst**

MS-BP nutzt die API "Notlage lösen" des MS-Notlage, um mitzuteilen, dass eine Notlage gelöst wurde.

------