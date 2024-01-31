# clearing

## Actions

### assets
#### Calls:
- [[clearings_model|service_clearings_model]].find()


### retrieve
#### Calls:
- [[clearings_model|service_clearings_model]].find()
- [[tariff|service_tariff]].customLabels()
- [[asset|service_asset]].get()
- [[clearing|service_clearing]].retrieve()


### commit
#### Calls:
- [[clearings_model|service_clearings_model]].find()
- [[access|service_access]].createClearingJWT()
- [[clearings_model|service_clearings_model]].insert()
- [[tariff|service_tariff]].getPrices()
- [[access|service_access]].createClearingJWT()
- [[clearings_model|service_clearings_model]].insert()
- [[debit|service_debit]].add()
- [[debit|service_debit]].closeBilling()

