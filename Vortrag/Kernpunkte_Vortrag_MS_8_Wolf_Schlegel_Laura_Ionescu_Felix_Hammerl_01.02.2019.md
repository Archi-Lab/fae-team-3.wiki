# Kernaussagen aus Felix Hammerls, Laura Ionescus und Wolf Schlegels Vortrag vom 01.02.19

1) Microservices sollten etwa so umfangreich sein, dass sie sich in wenigen Wochen neu Schreiben lassen. Es muss die richtige Balance gefunden werden. Um die richtige Größe zu finden sollte:

    ◦ Zunächst der Bounded Context identifiziert werden. Bei Bedarf sollte dieser weiter aufgeteilt werden.

    ◦ Zu grobe Aufteilung, d. h. zu umfangreiche MS, führen zu einem kleinen Monolithen mit seinen Problemen wie zu enge Kopplung oder Veränderungen welche sich an vielen Stellen auswirken und letztlich zu langsamer Entwicklung.

    ◦ Zu feine Aufteilung führt zu einer Masse an MS mit großem Kommunikationsoverhead.

2) Bei der Aufteilung von MS gilt: „Always follow the Domain!“

3) In einer MS-Architektur sollte „pull“ vor „push“ bevorzugt werden. Die Abhängigkeitsrichtung kann durch die Wahl des Kommunikationsparadigmas beeinflusst werden.

4) Pulling eignet sich gut für die automatische Abarbeitung von Eventstreams. Seltene oder nur einzeln auftretende Events, bzw. manuelle Fehlerbehandlung kann aber auch auf Pushing setzen.

5) „Big-Bang“ Releases sollten vermieden werden. Es ist besser Änderungen in kleinen Schritten (inkrementell) durchzuführen.

6) Choreographieren von MS erlaubt lose Kopplung und stellt den natürlichen Weg dar MS zu steuern. Folgende Punkte stehen jedoch zu beachten:

    ◦ Choreographierte MS arbeiten gut mit asynchroner Kommunikation zusammen, das Konzept ist einfach zu verstehen.

    ◦ Bei einer rein choreographierten Umgebung existiert keine „single source of truth“ mehr.

    ◦ Es existiert ein Mittelweg zwischen Orchestrierung und Choreographierung: High level orchestration and bilateral choreography

7) In weit entwickelten MS Umgebungen kann es sich lohnen Teile von MS in Bibliotheken oder Templates auszulagern. Es gilt weiterhin „use before reuse“.

8) Die Verwaltung von Geheimnissen sollte an einem zentralen Ort erfolgen. Geheimnisse sollten nur Verschlüsselt vorliegen.

9) Um Geheimnisse in die automatisierte Toolchain einzubinden sollte ein MS genutzt werden der Komponenten, welche Geheimnisse benötigen, diese bei ihrem Start genau einmal zur Verfügung stellt. Danach sollten die Komponenten Geheimnisse ausschließlich im Arbeitsspeicher halten.

10) Die Sicherheitsimplikationen welche durch Verwendung externer Software (Abhängigkeiten) entstehen sollten immer beachtet werden.

11) Es sollten automatisierte Wege existieren, um verwendete Software auf bekannte Sicherheitslücken zu überprüfen und gegebenenfalls auf erforderliche Softwareaktualisierungen hinzuweisen.

12) „Consumer driven contract tests“ können innerhalb von Organisationen, als Teil der Integrationstests, helfen das reibungslose Zusammenspiel von MS sicherzustellen.

## PDF Version
(Rechtsklick -> Ziel speichern unter)

[Kernaussagen (PDF)](Vortrag/Notizen/andere_Daten/Vortrag-IX-Stichpunkte.pdf)
