# Tariff-Microservice

## Überblick

Der Tariff-Microservice stellt eine Schnittstelle zur Verwaltung und Abfrage von Tarifen und Preisen für ein Energieanwendungsszenario im Rahmen des STROMDAO Energy Application Frameworks (EAF) bereit. Er ermöglicht das Festlegen von Preisen pro Kilowattstunde für verschiedene Tarifsegmente, das Abrufen aktueller und historischer Preisinformationen sowie die Bereitstellung von benutzerdefinierten Bezeichnungen für die Tarifsegmente.

Dieser Microservice ist flexibel konzipiert, um sich an verschiedene Energieanwendungsszenarien anzupassen. Er ist skalierbar, um bei Bedarf eine steigende Anzahl von Benutzern und Daten zu verarbeiten und ist zuverlässig, um eine hohe Verfügbarkeit der Preisinformationen jederzeit zu gewährleisten.

## Nutzung

Der Tariff-Microservice kann in Energieanwendungen verwendet werden, um die aktuellen und historischen Preise für verschiedene Tarifsegmente bereitzustellen. Diese Informationen können verwendet werden, um Energiekosten zu optimieren und den Energieverbrauch zu steuern.

Darüber hinaus ermöglicht der Microservice den Vergleich von Preisen verschiedener Energieanbieter, um die kostengünstigste Option zu finden, sowie die Analyse von Preisverläufen, um zukünftige Preisänderungen vorherzusagen. Diese Fähigkeiten unterstützen das Treffen fundierter Entscheidungen in Bezug auf den Energieverbrauch.

## Zusätzliche Informationen

Der Tariff-Microservice ist der einzige Dienst, der innerhalb des STROMDAO EAF den Algorithmus für einen dynamischen/variablen Stromtarif ausführt. Durch die Kapselung dieser Funktionalität ist gewährleistet, dass alle Verarbeitungsschritte innerhalb des Frameworks denselben Algorithmus nutzen und inkonsistente Berechnungen bei Änderungen am Algorithmus vermieden werden.