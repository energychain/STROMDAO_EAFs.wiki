![](https://corrently.io/uploads/images/gallery/2024-01/scaled-1680-/sample-screen-microservicecalls.png)

Der vollautomatisierte Prozess für dynamische Stromtarife des STROMDAO Energy Application Frameworks beinhaltet die Schritte:

1. **Ablesung**: Der Metering Service startet mit der präzisen Erfassung des Stromverbrauchs durch intelligente Zähler (Smart Meters), die kontinuierlich Echtzeitdaten über die Stromnutzung liefern.

2. **Aufbereitung**: Die erfassten Daten werden anschließend durch den Metering Service aufbereitet. Dies umfasst die Validierung, Konsolidierung und eventuell die Anreicherung der Daten, um sicherzustellen, dass sie korrekt und vollständig für die weiteren Prozessschritte vorliegen.

3. **Settlement**: Basierend auf den aufbereiteten Daten, führt der Metering Service die Abrechnung (Settlement) durch. Hier werden die dynamischen Tarife angewendet, und der tatsächliche Stromverbrauch wird mit den aktuellen Preisen verrechnet, um die Kosten für den Verbraucher zu berechnen.

4. **Clearing**: Im Clearing-Schritt übernimmt der Metering Service die Abstimmung zwischen Verbrauchern und Stromlieferanten. Dabei werden alle Abrechnungen konsolidiert, um eine transparente und einheitliche Übersicht über Forderungen und Verbindlichkeiten zu gewährleisten.

5. **Debit**: Abschließend erfolgt die Erfassung der Zahlungsströme durch den Metering Service, indem die Zahlungen der Verbraucher verarbeitet und auf die Konten der Energieversorger übertragen werden. Bei Bedarf werden Mahnverfahren oder Zahlungserinnerungen ausgelöst.

Jedes dieser Ereignisse wird durch den Metering Service getriggert, der als Kernmodul innerhalb des STROMDAO Energy Application Frameworks fungiert. Die Automatisierung und Integration dieser Schritte ermöglichen eine effiziente und zeitnahe Abwicklung des Gesamtprozesses von der Erfassung bis zur finalen Zahlung.