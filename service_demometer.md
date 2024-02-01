# Service: demometer

## Method populate24h
### Calls:
- [[metering|service_metering#method-lastReading]].lastReading()
- [[metering|service_metering#method-updateReading]].updateReading()

```mermaid
graph TD
   demometer.populate24h --> metering.lastReading
   demometer.populate24h --> metering.updateReading
``` 

