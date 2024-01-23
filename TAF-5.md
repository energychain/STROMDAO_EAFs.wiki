# TAF 5 Ereignisvariable Tarife 

## Definition
Ereignisabhängiger Stromtarif in definierten Tarifstufen: Die Ereignisse können SMGW-intern oder durch einen externen berechtigten Akteur hervorgerufen werden.

Das STROMDAO EAF wird den Tarifanwendungsfall 5 (TAF-5), der sich auf die Fernauslesung von Messdaten aus der Hauptmessung verschiedener Sparten (Mehrsparten-Metering) bezieht, durch Implementierung folgender technischer Komponenten und Prozesse adressieren:

1. **Integration des Smart Meter Gateway (SMGW)**: Das System wird mit dem Smart Meter Gateway (SMGW) oder einem erweiterten intelligenten Messsystem (iMSys) gekoppelt, das die abrechnungsrelevanten Messwerte von modernen Messeinrichtungen zyklisch oder bei Bedarf erfasst. Dazu gehören Daten aus allen relevanten Sparten wie Strom, Gas, Trinkwasser und Fernwärme/-kälte.

2. **Datenübermittlung an Marktteilnehmer**: Die erfassten Daten werden über sichere API-Kanäle an berechtigte Marktteilnehmer, wie Lieferanten und Messstellenbetreiber, übermittelt. Diese Daten umfassen Zählerstände und Zeitreiheninformationen.

3. **Abrechnungsservice**: Ein dedizierter Microservice innerhalb des STROMDAO EAF verarbeitet die erhaltenen Messdaten, um sie für abrechnungsrelevante Zwecke aufzubereiten, einschließlich turnusmäßiger oder spontaner Ablesung bei Nutzerwechseln.

4. **Transparente Datenbereitstellung**: Der STROMDAO EAF wird es ermöglichen, dass der Letztverbraucher über eine Benutzeroberfläche (z. B. die "Mein Stadtwerk App") Zugang zu seinen Verbrauchsdaten über alle Sparten erhält, was die Transparenz fördert und das Bewusstsein für den eigenen Energieverbrauch erhöht.

5. **Dynamische Preismodelle**: Durch die Möglichkeit, Verbrauchszeitreihen aus verschiedenen Sparten zu erfassen, könnte das System dynamische Preismodelle unterstützen, die auf tatsächlichem Verbrauchsverhalten basieren.

6. **Kosteneinsparungen für Messdienste**: Die Fernauslesung über das SMGW ersetzt die Notwendigkeit für physische Vor-Ort-Ablesungen, was die Kosten für diesen Service verringert.

7. **Standards und Konformität**: Die Lösung wird entsprechend den energiewirtschaftlichen Standards und Datenschutzrichtlinien konzipiert, um die Integrität und Sicherheit der übermittelten Daten zu garantieren.

8. **Erweiterbare Architektur**: Das STROMDAO EAF könnte problemlos um zusätzliche Module oder Services erweitert werden, um neue Anforderungen oder Änderungen in den Regelungen für Mehrsparten-Metering zu berücksichtigen.

9. **Effizienter Datenaustausch und -verarbeitung**: Eine leistungsfähige Datenverarbeitungsinfrastruktur, die große Mengen von Messwerten verarbeiten kann, um zeitnahe und genaue Informationen für die Abrechnung und das Verbrauchsmanagement zu liefern.

10. **Datenzugriff und Schnittstellen**: Entwickler und externe Systeme könnten über definierte APIs auf die Daten und Funktionalitäten des Mehrsparten-Meterings zugreifen und diese in ihre Anwendungen einbinden.
