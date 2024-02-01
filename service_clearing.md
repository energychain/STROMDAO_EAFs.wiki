# Service: clearing

## Method assets
### Calls:
- [[clearings_model|service_clearings_model]].find()

```mermaid
graph TD
   clearing.assets --> clearings_model.find
``` 


## Method retrieve
### Called by:
- [[clearing|service_clearing]].retrieve()
- [[statistics|service_statistics]].overview()

### Calls:
- [[clearings_model|service_clearings_model]].find()
- [[tariff|service_tariff]].customLabels()
- [[asset|service_asset]].get()
- [[clearing|service_clearing]].retrieve()

```mermaid
graph TD
   clearing.retrieve --> clearing.retrieve
   statistics.overview --> clearing.retrieve
   clearing.retrieve --> clearings_model.find
   clearing.retrieve --> tariff.customLabels
   clearing.retrieve --> asset.get
   clearing.retrieve --> clearing.retrieve
``` 


## Method commit
### Called by:
- [[debit|service_debit]].closeBilling()
- [[metering|service_metering]].updateReading()

### Calls:
- [[clearings_model|service_clearings_model]].find()
- [[access|service_access]].createClearingJWT()
- [[clearings_model|service_clearings_model]].insert()
- [[tariff|service_tariff]].getPrices()
- [[access|service_access]].createClearingJWT()
- [[clearings_model|service_clearings_model]].insert()
- [[debit|service_debit]].add()
- [[debit|service_debit]].closeBilling()

```mermaid
graph TD
   debit.closeBilling --> clearing.commit
   metering.updateReading --> clearing.commit
   clearing.commit --> clearings_model.find
   clearing.commit --> access.createClearingJWT
   clearing.commit --> clearings_model.insert
   clearing.commit --> tariff.getPrices
   clearing.commit --> access.createClearingJWT
   clearing.commit --> clearings_model.insert
   clearing.commit --> debit.add
   clearing.commit --> debit.closeBilling
``` 

