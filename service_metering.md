# Service: metering

## Method assets
### Calls:
- [[readings_model|service_readings_model]].list()
- [[readings_model|service_readings_model]].find()

```mermaid
graph TD
   metering.assets --> readings_model.list
   metering.assets --> readings_model.find
``` 


## Method lastReading
**Last processed Reading of a Meter**
Allows to retrieve last meter reading with virtual meters of tariff segments.
### Called by:
- [[demometer|service_demometer]].populate24h()

### Calls:
- [[readings_model|service_readings_model]].find()

```mermaid
graph TD
   demometer.populate24h --> metering.lastReading
   metering.lastReading --> readings_model.find
``` 


## Method updateReading
**Update a meter reading**
Stores meter reading update and runs settlement on delta to last reading value. Does auto clearing in case enabled in `runtime.settings.js`.
### Called by:
- [[debit|service_debit]].closeBilling()
- [[demometer|service_demometer]].populate24h()

### Calls:
- [[readings_model|service_readings_model]].find()
- [[tariff|service_tariff]].customLabels()
- [[access|service_access]].verifySelf()
- [[readings_model|service_readings_model]].insert()
- [[access|service_access]].verifySelf()
- [[settlement|service_settlement]].retrieve()
- [[access|service_access]].createReadingJWT()
- [[readings_model|service_readings_model]].find()
- [[readings_model|service_readings_model]].insert()
- [[readings_model|service_readings_model]].remove()
- [[readings_model|service_readings_model]].insert()
- [[readings_model|service_readings_model]].update()
- [[clearing|service_clearing]].commit()
- [[readings_model|service_readings_model]].update()

```mermaid
graph TD
   debit.closeBilling --> metering.updateReading
   demometer.populate24h --> metering.updateReading
   metering.updateReading --> readings_model.find
   metering.updateReading --> tariff.customLabels
   metering.updateReading --> access.verifySelf
   metering.updateReading --> readings_model.insert
   metering.updateReading --> access.verifySelf
   metering.updateReading --> settlement.retrieve
   metering.updateReading --> access.createReadingJWT
   metering.updateReading --> readings_model.find
   metering.updateReading --> readings_model.insert
   metering.updateReading --> readings_model.remove
   metering.updateReading --> readings_model.insert
   metering.updateReading --> readings_model.update
   metering.updateReading --> clearing.commit
   metering.updateReading --> readings_model.update
``` 

