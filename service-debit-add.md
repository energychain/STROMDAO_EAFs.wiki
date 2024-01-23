# Methode "add" des Microservice "debit" `/api/debit/add`

Der Microservice "debit" ist verantwortlich für die Führung der Stromkonten. Eine seiner Funktionen ist die Methode "add", die das Hinzufügen von Positionen zu den Stromkonten ermöglicht.

## Funktion und Anwendung

Die Methode "add" ermöglicht es, einzelne Posten zur Abrechnung eines Stromkontos hinzuzufügen. Diese Posten repräsentieren einzelne Produkte, wobei die Strommenge die Anzahl angibt, wie oft dieses Produkt bezogen oder erhalten wurde.

Die Methode "add" spielt eine entscheidende Rolle bei der Verwaltung der Stromkonten, da sie die genaue Erfassung und Abrechnung der bezogenen Produkte und Dienstleistungen ermöglicht. Sie trägt zur Genauigkeit und Transparenz der Abrechnungsprozesse bei und unterstützt die Einhaltung regulatorischer Standards.

## Aufruf und Integration

Die Methode "add" wird vom Microservice `clearing` und dessen Methode `commit` [[service-clearing-commit]] aufgerufen. Dies zeigt die enge Integration und Zusammenarbeit der verschiedenen Microservices innerhalb des STROMDAO EAF.

Der `clearing` Service ist verantwortlich für die Abrechnung und führt nach dem Erhalt einer neuen Zählerablesung automatisch ein Clearing durch. Im Rahmen dieses Prozesses ruft der `clearing` Service die Methode "add" des `debit` Service auf, um die entsprechenden Posten zur Abrechnung hinzuzufügen.

## Zusammenfassung

Die Methode "add" des `debit` Service ist ein wesentliches Element im Abrechnungsprozess des STROMDAO EAF. Sie ermöglicht die genaue und transparente Abrechnung von Stromkonten und unterstützt die effiziente und regulatorisch konforme Verwaltung von Energieprodukten und -dienstleistungen..