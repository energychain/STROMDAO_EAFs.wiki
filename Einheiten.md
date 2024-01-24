# Verwendung von Einheiten im STROMDAO Energy Application Framework (EAF)

Das STROMDAO Energy Application Framework (EAF) verwendet eine spezifische Einheitensystematik, um die Genauigkeit und Konsistenz der Datenverarbeitung zu gewährleisten.

## Strommengen

Die grundlegende Einheit für Strommengen im STROMDAO EAF ist die Wattstunde (Wh). Das Framework arbeitet intern immer mit ganzen Zahlen, die kaufmännisch gerundet werden. Dies bedeutet, dass 100Wh intern als 100Wh behandelt werden, obwohl sie in der Anzeige des Webinterfaces als 0,1kWh dargestellt werden. Diese Methode stellt sicher, dass die Datenverarbeitung präzise und konsistent ist, unabhängig von der Darstellung im Webinterface.

## Zeiteinheiten

Zeiteinheiten werden im STROMDAO EAF in Form von Timestamps verarbeitet. Ein Timestamp ist eine Darstellung eines bestimmten Zeitpunkts, ausgedrückt in Millisekunden seit dem 1. Januar 1970. Diese Methode ermöglicht eine genaue und effiziente Verarbeitung von Zeitdaten, die für die Überwachung und Analyse des Stromverbrauchs und der damit verbundenen CO2-Emissionen unerlässlich ist.

## CO2-Emissionen

Die Einheit für CO2-Emissionen im STROMDAO EAF ist Gramm (g). Dies ermöglicht eine genaue Erfassung und Analyse der Treibhausgasemissionen, die mit dem Stromverbrauch verbunden sind. Durch die Verwendung von Gramm als Einheit kann das Framework die Emissionen präzise messen und verfolgen, was für das CO2-Accounting und die Erreichung von Klimazielen von entscheidender Bedeutung ist.

Zusammenfassend lässt sich sagen, dass das STROMDAO EAF durch die Verwendung spezifischer Einheiten für Strommengen, Zeiteinheiten und CO2-Emissionen eine genaue und konsistente Datenverarbeitung gewährleistet. Dies trägt dazu bei, die Zuverlässigkeit und Effizienz des Frameworks bei der Überwachung und Analyse des Stromverbrauchs und der damit verbundenen CO2-Emissionen zu verbessern..