# Methode "addSettlement" des Microservice "balancing" `/api/balancing/addSettlement`

Die Methode `addSettlement` ist ein zentraler Bestandteil des Balancing Service im STROMDAO Energy Application Framework (EAF). Sie ermöglicht die genaue Nachverfolgung und Abrechnung von Energieverbrauch und -erzeugung für jeden Bilanzierungspunkt.

## Funktion und Ablauf

Die `addSettlement` Methode wird im Rahmen des Settlement-Prozesses aufgerufen, der Teil der Verarbeitung von Zählerständen ist. Ihre Hauptaufgabe besteht darin, neue Buchungen zur aktuellen Bilanz eines Stromprodukts an einem Bilanzierungspunkt hinzuzufügen.

Ein typischer Buchungssatz könnte beispielsweise lauten: "PV Anlage A liefert an Vermarkter B X kWh". In diesem Fall werden bei A und B in der Bilanz die Buchungen berücksichtigt.

Die Methode prüft zunächst, ob die Bilanzen bereits abgeschlossen (sealed) sind. Ist dies der Fall, wird der Vorgang als sogenannter Klärfall gespeichert. Ist die Bilanz noch offen (unsealed), wird der Buchungssatz als Transaktion in das Kontenbuch geschrieben.

Parallel zur Energiemenge des Buchungssatzes werden auch die CO2 Äquivalente (CO2eq) im Buchungssatz mitgeführt. Für jeden Bilanzierungspunkt kann hinterlegt werden, ob es sich beim Settlement um einen Bezug oder eine Einspeisung handelt und welcher Bilanzierungspartner das "Gegenkonto" ist.

## Besonderheiten und Hinweise

Wurde keine Bilanzierungsregel für einen Bilanzierungspunkt hinterlegt, nimmt die Methode `addSettlement` als Gegenkonto `eaf_generic_balancegroup` an und bucht gegen dieses Konto. Es ist jedoch empfehlenswert, dass Buchungen gegen dieses Konto vollständig vermieden werden.

Die `addSettlement` Methode spielt eine entscheidende Rolle bei der Sicherstellung der Bilanzintegrität und der transparenten und fälschungssicheren Dokumentation aller Energieflüsse.