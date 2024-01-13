Dieser Dienst ermöglicht es Nutzern des STROMDAO Energy Application Framework, Messwerte in einer InfluxDB zu speichern. Dies erlaubt die Analyse von Energiedaten, beispielsweise mit Grafana.

Der Dienst selbst stellt ein generisches Wrapper für die InfluxDB-API bereit. Sein Hauptzweck besteht jedoch darin, auf Ereignisse anderer Dienste zu hören und diese in Einfügungen in eine InfluxDB-Datenbank zu übersetzen.

**Funktionsweise**

Der Dienst empfängt Ereignisse von anderen Diensten und wandelt diese in Messwerte um, die in die InfluxDB geschrieben werden. Die Messwerte werden dabei in einem vordefinierten Format gespeichert, das es ermöglicht, sie mit Grafana oder anderen Analysetools zu visualisieren.

**Vorteile**

Die Nutzung dieses Dienstes bietet folgende Vorteile:

-   Einfache Speicherung und Analyse von Energiedaten
-   Möglichkeit, Daten aus verschiedenen Quellen zu sammeln und zu analysieren
-   Hohe Skalierbarkeit und Verfügbarkeit
-   Einfache Integration mit anderen Diensten des STROMDAO Energy Application Framework

**Konfiguration**

Der Dienst kann von anderen Diensten des STROMDAO Energy Application Framework genutzt werden, wenn die Umgebungsvariablen (oder in der `.env`) die entsprechenden Konfigurationen vorgenommen wurden, die eine Verbindung zu einem InfluxDB Server erlaubt:

```
INFLUXDB_URL=http://localhost:8086
INFLUXDB_DATABASE=databse name
```

