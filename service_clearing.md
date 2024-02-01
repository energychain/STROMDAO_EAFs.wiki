# Service: clearing

## Method assets
### Calls:
- [[clearings_model|service_clearings_model#method-find]].find()

```mermaid
graph TD
   clearing.assets --> clearings_model.find
``` 


## Method retrieve
### Called by:
- [[clearing|service_clearing#method-retrieve]].retrieve()
- [[statistics|service_statistics#method-overview]].overview()

### Calls:
- [[clearings_model|service_clearings_model#method-find]].find()
- [[tariff|service_tariff#method-customLabels]].customLabels()
- [[asset|service_asset#method-get]].get()
- [[clearing|service_clearing#method-retrieve]].retrieve()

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
- [[debit|service_debit#method-closeBilling]].closeBilling()
- [[metering|service_metering#method-updateReading]].updateReading()

### Calls:
- [[clearings_model|service_clearings_model#method-find]].find()
- [[access|service_access#method-createClearingJWT]].createClearingJWT()
- [[clearings_model|service_clearings_model#method-insert]].insert()
- [[tariff|service_tariff#method-getPrices]].getPrices()
- [[access|service_access#method-createClearingJWT]].createClearingJWT()
- [[clearings_model|service_clearings_model#method-insert]].insert()
- [[debit|service_debit#method-add]].add()
- [[debit|service_debit#method-closeBilling]].closeBilling()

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

