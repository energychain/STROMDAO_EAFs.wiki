# Methode "retrieve" des Microservice "clearing" `/api/clearing/retrieve`

Die Methode "retrieve" ist ein integraler Bestandteil des Clearing Service im STROMDAO Energy Application Framework (EAF). Sie ermöglicht es, das Clearing für einen bestimmten Stromzähler oder Netzanschlusspunkt abzurufen.

## Funktion und Anwendung

Das Clearing ist das Ergebnis des Settlements und der Zuordnung von Stromverbrauchsmengen zu einem Tarifsegment und damit einem Geldbetrag. Es stellt die endgültige Abrechnung dar, die auf der Grundlage der gemessenen Verbrauchsdaten und der zugeordneten Tarife erstellt wird.

Die Methode "retrieve" wird unter anderem durch die "Mein Stadtwerk" App sowie weitere Berichte des STROMDAO EAFs aufgerufen. Sie dient dazu, die Abrechnungsdaten für einen bestimmten Zählerstand oder Netzanschlusspunkt zu ermitteln und bereitzustellen.

## Ablauf

1.  Die Methode "retrieve" wird aufgerufen, um das Clearing für einen bestimmten Zählerstand oder Netzanschlusspunkt abzurufen.
2.  Der Clearing Service greift auf die vom Metering Service erfassten Zählerstände und die Zeitpunkte dieser Ablesungen zurück.
3.  Diese Daten werden mit den vom Tariff Service verwalteten Preisinformationen der Tarifsegmente verknüpft.
4.  Das Ergebnis ist das Clearing, das die endgültige Abrechnung darstellt.

## Bedeutung

Die Methode "retrieve" spielt eine entscheidende Rolle im Abrechnungsprozess des STROMDAO EAF. Sie ermöglicht eine genaue und faire Abrechnung, die auf den tatsächlichen Verbrauchsdaten und den zugeordneten Tarifen basiert. Dies trägt zur Transparenz und zum Vertrauen der Kunden bei und unterstützt die Einhaltung von Compliance-Anforderungen..