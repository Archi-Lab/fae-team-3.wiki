# Kernaussagen aus Christian Fröhlingsdorfs Vortrag vom 25.01.19

1) Wenn eine Microservicearchitektur im Backend umgesetzt ist stellt es die nächste Herausforderung dar, eine Software zur Komposition dieser in einer UI zu erstellen. Insbesondere wenn, wie im betrachteten Fall nahezu jede Backendfunktionalität mit einer Frontendfunktionalität verwoben ist.

	◦ Ein monolithisches Frontend würde die Entwicklung bremsen.

	◦ Auch eine Single Page Application (SPA)  würde das Problem nicht verringern, da auch bei dieser alle Entwickler an einem gemeinsamen Coderepository arbeiten müssten.

	◦ Das Konzept des „Atomic Design“, bei dem das Frontend in Komponenten aufgeteilt wird, welche dann statisch auf dem Server zusammengebaut werden, wäre prinzipiell eine Lösung gewesen, hätte es jedoch nicht erlaubt dynamische Seiten mit Kundenindividuellen Inhalten auszuliefern.

	◦ Die Implementierung von UI-Komponenten (Portalansatz) in jeweils einzelnen Microservices hinter Loadbalancern wäre prinzipiell eine Lösung gewesen. Es wären jedoch folgende Nachteile zu erwarten gewesen:

		▪ Keine wirkliche Entkopplung von UI-Komponenten

		▪ Mehrfache Implementierung grundlegender Funktionen (etwa Warenkorb)

		▪ Mangelhafte Konsistenz im Erscheinungsbild

2) Die Grundsätzliche Idee der Architektur aus dem Backend sollte in das Frontend übertragen werden.

	◦ Einzelne (UI-)Fragments werden mittels Templates und enthaltenden Include-Direktiven für Fragments kombiniert.

	◦ Jeder MS stellt durch ihn verantwortete Fragments zur Verfügung.

	◦ Einzelne MS stellen die Templates für Seiten zur Verfügung.

	◦ Services werden orchestriert durch eine Komponente (DUC) welche die Templates parst, inkludierte Elemente anfordert und die Ergebnisse dann zusammenstellt.

3) DUC ist selbst aus Microservices aufgebaut, um die Skalierbarkeit und Performance zu gewährleisten.

4) Die DUC kann, analog zu Featuretoggles, auch das A/B-Testen unterstützen.

5) Durch die Aufteilung der GUI in Fragments wurde die Autonomie der Teams erhöht. Jedes Team stellt seine Fragments eigenverantwortlich zur Verfügung.

6) Die Komplexität der Landschaft wird durch Fragments erhöht. Tests sind aufwändiger. Die Orchestrierungskomponente mindert dieses Problem jedoch wieder.

7) Bei der Entwicklung von neuen Lösungen sollte sich soweit wie möglich an bestehenden Standards orientiert werden. Dies erleichtert die Integration und erhöht das Verständnis bei den Entwicklern.

8) Microservices und Microservice basierte Architekturen sind ein Investment. Vor einer Entscheidung sollte sich das betreffende Unternehmen über Vorteile und Nachteile klar sein.

9) Kerngedanke von MS ist Skalierung. Es soll nicht nur die Performance der Software einfach skaliert werden, sondern es wird mit MS auch möglich Teams und Entwickler besser zu skalieren.


## PDF Version
(Rechtsklick -> Ziel speichern unter)

[Kernaussagen (PDF)](Vortrag/Notizen/andere_Daten/Vortrag-VIII-Stichpunkte.pdf)
