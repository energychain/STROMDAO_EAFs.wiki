# Service: demometer

## Method populate24h
### Calls:
- [[metering|service_metering]].lastReading()
- [[metering|service_metering]].updateReading()

```mermaid
graph TD
   demometer.populate24h --> metering.lastReading
   demometer.populate24h --> metering.updateReading
``` 

