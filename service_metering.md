# metering

## Actions

### assets
#### Calls:
- [[readings_model|service_readings_model]].list()
- [[readings_model|service_readings_model]].find()


### lastReading
**Last processed Reading of a Meter**
Allows to retrieve last meter reading with virtual meters of tariff segments.
#### Calls:
- [[readings_model|service_readings_model]].find()


### updateReading
**Update a meter reading**
Stores meter reading update and runs settlement on delta to last reading value. Does auto clearing in case enabled in `runtime.settings.js`.
#### Calls:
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

