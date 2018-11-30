# REST-API Dokumentation

## APIs

(Rechtsklick -> Ziel speichern unter)

[API (PDF)](API/subfold/afile.pdf)

vers test 2 [API (PDF)](files/afile.pdf)

[test_anders](API/subfold/api_test_test.md)


## APIs MS-Notlage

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

## APIs MS-BP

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

