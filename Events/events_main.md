# Events  

### Erzeugte Events:  
Notlage Topic:  
Kafka Topic: Notlage.t  
"idOrigin" ist die ID des Events, aus dem wir die Notlage generiert haben. Diese sollte eine UUID sein.  


```json
{  
  "notlageId":1,  
  "dvp":
      {"dvpID":1442},  
  "status":"IN_BEARBEITUNG",   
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



BP Kontext BeN Topic (Bezugsperson, Kontext: "Behebung einer Notlage"-Topic):  
Kafka Topic: BPMeta.t 


Dies hier ist nur das grobe Konzept, was auf dem Kafka Topik gepostet werden soll.  

bp_id  
bp_id_ext  
kontaktdaten  
anwesenheitList  
kommunikationskanalList    

  

### Kafka Event Struktur  

![](Grafk-Events-19-02-02.png)

------

## Externe Events

------

### Stream: UVE Topic (aus Domäne "Ungewöhnliches Verhalten")

------

**Ungewöhnliches Verhalten liegt vor**

Event wird von externen Domänen generiert und informiert darüber, dass sich eine DVP ungewöhnlich verhält.
Daraus bildet der MS-Notlage eine Notlage, über die BPs informiert werden sollen.

------

### Stream: Event Bus (aus Domäne "Ungewöhnlicher Ort")

------

**DVP befindet sich an ungewöhnlichem Ort**

Event wird von externen Domänen generiert und informiert darüber, dass sich eine DVP an einem für sie ungewöhnlichen Ort befindet.
Daraus bildet der MS-Notlage eine Notlage, über die BPs informiert werden sollen.

------

### Stream: Bezugsperson Topic (aus Domäne "Dementiell veränderte Person")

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

MS-Notlage generiert eine Notlage und teilt diese über den Notlage Topic Event-Stream.
MS-BP lauscht darauf und benachrichtigt die entsprechenden Bezugspersonen über die Notlage.
Dieses Event wird auch für Änderungen an der Notlage genutzt.

------

### MS-Bezugsperson / MS-BP

------

**Daten der Bezugsperson in dem Kontext unserer Domäne haben sich geändert**

MS-BP generiert bei Änderung an einer Bezugsperson ein Event, auf das der MS-FA lauscht.

------

**API-CALL: Bezugsperson hat eine Notlage bestätigt und schickt sich an, diese zu lösen**

MS-BP nutzt die API "Notlage bestätigen" des MS-Notlage, um mitzugteilen, dass eine Notlage bestätigt wurde.

------

**API-CALL: Bezugsperson hat eine Notlage in der echten Welt gelöst**

MS-BP nutzt die API "Notlage lösen" des MS-Notlage, um mitzuteilen, dass eine Notlage gelöst wurde.

------

------

### Alte Versionen des Event Models

------

**Version 1**

![](Grafik-Events.jpg)

------

**Version 2**

![](Grafik-Events-2.jpg)

------

**Version 3**

![](Grafik-Events.png)