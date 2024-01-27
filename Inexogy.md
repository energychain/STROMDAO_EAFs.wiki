# Discovergy EAF Connector

## Überblick
Der [Discovergy EAF Connector](https://github.com/energychain/discovergy-eaf-connector) ist ein Kommandozeilen-Tool, das für Stadtwerke und regionale Versorger entwickelt wurde. Es ermöglicht das Abrufen von hochfrequenten Zählerständen von Discovergy-Zählern und die Übermittlung dieser Daten an die EAF-Schnittstelle des Stromversorgers. Der Connector ist in Node.js programmiert und kann über die Befehlszeile ausgeführt werden.

## Integration in das Energy Application Framework (EAF)
Innerhalb des EAF werden Discovergy Zähler über den Connector als "Concentrator" angebunden. Die erforderlichen Berechtigungen für den Connector, um Daten von beliebigen Discovergy Zählern zu übermitteln, werden mittels eines `READING_TOKEN` eingerichtet. Dieser Token wird über die Admin-UI unter der Route `/devUI/uc_concentrator.html` erstellt.

## Verwendungszweck
Nachdem der Connector Daten von Discovergy Zählern abgerufen hat, werden diese innerhalb des EAF für weitere Anwendungen genutzt. Dazu gehören die Verarbeitung in dynamischen Stromtarifen oder die Bilanzierung, beispielsweise für Mieterstrommodelle.

## Datenabruf
Die Abfrage der Zählerstände erfolgt durch die Discovergy API. Dank dieser Anbindung kann eine zeitnahere Verfügbarkeit der Daten gewährleistet werden, als dies üblicherweise über die Marktkommunikation möglich ist.

## [Installation und Ausführung des Connectors](https://www.npmjs.com/package/discovergy-eaf-connector)

