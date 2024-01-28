# Stromkollektiv mit EAF
**Ein Stromkollektiv ist eine Form der gemeinschaftlichen Organisation und Nutzung von Strom. Es handelt sich um einen Zusammenschluss von Menschen, die gemeinsam Strom erzeugen, verbrauchen und verwalten. Die Idee hinter einem Stromkollektiv ist es, die Energieversorgung demokratischer und nachhaltiger zu gestalten. Durch die gemeinschaftliche Nutzung und Verwaltung von Strom können die Abhängigkeit von großen Energiekonzernen verringert und lokale Energiequellen genutzt werden. Das STROMDAO EAF übernimmt bei einem Stromkollektiv die technische Umsetzung und Verwaltung automatisiert, indem es die für den operativen Betrieb notwendigen Prozesse durchführt.**

## Beispiel: Einrichtung eines Stromkollektivs im STROMDAO EAF

### Einleitung

In diesem Dokument wird die Umsetzung eines Stromkollektivs innerhalb des Energy Autonomous Frameworks (EAF) von STROMDAO anhand von vier Haushalten erläutert. Dabei werden die Prozesse beschrieben, durch die Überschüsse von Photovoltaikanlagen (PV-Anlagen) innerhalb des Kollektivs verteilt und genutzt werden können.

### Szenario

#### Teilnehmer

- **Haushalt1** - besitzt eine Photovoltaikanlage
- **Haushalt2** - besitzt eine Photovoltaikanlage
- **Haushalt3** - besitzt eine Photovoltaikanlage und hat momentan einen Energieüberschuss
- **Haushalt4** - besitzt keine eigene Stromerzeugung und benötigt Energie

#### Ziel

Das Ziel ist es, den Überschussstrom von Haushalt3 effizient an Haushalt4 und bei Bedarf an Haushalt1 und Haushalt2 zu verteilen, um eine optimierte Nutzung der lokal erzeugten Energie innerhalb des Stromkollektivs zu ermöglichen.

### Systemkonfiguration

#### PV-Anlagen Integration

Jede Photovoltaikanlage ist mit dem STROMDAO EAF verbunden und sendet Daten über die aktuelle Erzeugung und den Verbrauch in Echtzeit.

#### Verarbeitung

Innerhalb des EAF erfolgt die Verarbeitung und Umsetzung entlang der folgenden Prozessschritte:

1. [[Metering]] Messung des Stromverbrauchs und der Erzeugung für jeden Haushalt.
2. [[Settlement]] Berechnung von Überschüssen und Defiziten in Echtzeit.
3. [[balancing-service]] Automatische Allokation des Überschussstroms von Haushalt3 an andere Haushalte, die einen Bedarf haben.


#### Beispielhafter Prozessablauf

1. **Energieerzeugung**: Haushalt1-3 erzeugen Strom über ihre PV-Anlagen.
2. **Überschussidentifikation**: Das System identifiziert, dass Haushalt3 einen Überschuss hat.
3. **Bedarfsanalyse**: Gleichzeitig wird ermittelt, dass Haushalt4 (und ggf. Haushalt1 und Haushalt2) einen Energiebedarf aufweist.
4. **Stromzuteilung**: Die Merit Order Liste der Bilanzierung leitet den Überschussstrom automatisch an Haushalt4 weiter.
5. **Abrechnung**: Das System berechnet den Wert des transferierten Stroms und verrechnet diesen zwischen Haushalt3 und Haushalt4.
6. **Bestätigung und Dokumentation**: Alle Transaktionen und Energieflüsse werden im dezentralen Ledger festgehalten und für die Mitglieder des Kollektivs einsehbar gemacht.

Der Einsatz des STROMDAO EAF ermöglicht es den Haushalten, kosteneffizient und nachhaltig in einem Stromkollektiv zu agieren. Das automatisierte Energie- und Finanzmanagement sorgt für eine transparente und faire Abrechnung untereinander und macht die Energieversorgung demokratischer und unabhängiger von externen Versorgern.




