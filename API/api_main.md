# REST-API Dokumentation

Anhand des Zustandsdiagramms wurden folgende APIs für die Microservices identifiziert und konstruiert.  

### Zustände

Das Zustandsdiagramm beschreibt die Zustände und Zustandsübergänge die die Objekte in den einzelnen Kontexten annehmen können.

  ![Zustände](SMD.png)

## APIs

Folgende APIs wurden identifiziert und realisiert. Nach der Umstellung auf Eventing werden aktuell nur noch folgende APIs benötigt:  

------

**URI:** /Notlage/{id}/Bestaetigen PUT

```
**Erwartet:**

	BP
	
**Antwort:**

	Ressource Notlage  
	Link /Notlage/{id}/Loesen  
	Link self  
```

------

**URI:** /Notlage/{id}/Loesen PUT

```
**Erwartet:**

	BP
	
**Antwort:**

	Ressource Notlage   
	Link self  
```

------

Vollständigkeitshalber existieren weitere APIs, deren Funktionalität durch Event-Streams abgedeckt wird. Für eine höhere Ausfallsicherheit existieren für alle Zustandsübergänge API-Aufrufe, auch wenn alle, bis auf die zwei oben beschriebenen, im Normalfall nicht verwendet werden sollten.

![](APIs.png)

  


## Version 1

**APIs MS-Notlage**

------

**URI:** /Notlage POST

```
**Erwartet:**

	DVP-ID
	
	Nachricht
	
**Antwort:**

	URI Notlage
```

------

**URI:** /Notlage/{id} GET

```
**Antwort:**

	Notlage
	
	URI Notlage
```

------

**URI:** /Notlage/{id} POST

```
**Erwartet:**

	Notlage
	
**Antwort:**

	URI Notlage
```

------

**APIs MS-BP**

------

**URI:** /Benachrichtigung POST

```
**Erwartet:**

	URI Notlage
	
**Antwort:**
```

------

**URI:** /Bezugsperson POST

```
**Erwartet:**

	BP
	
	zugehörige DVPs
	
	Kontaktdaten
	
**Antwort:**

	URI Bezugsperson
```

------

**URI:** /Bezugsperson/{id} GET

```
**Antwort:**

	BP
	
	URI Bezugsperson
```

------

**URI:** /Bezugsperson/{id} DELETE

```
**Antwort:**

	BP (gelöschte)
```

------

