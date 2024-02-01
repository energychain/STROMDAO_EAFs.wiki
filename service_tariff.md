# Service: tariff

## Method customLabels
**Provides user-defined labels for instance-specific tariff segments**
The customLabels action related to tariffs provides custom labels for the tariff segments in an instance.These are mapped to correspond with the specific use case, such as representing tariffs like `peak` and `off-peak`.The internal identifiers range from `virtual_1` to `virtual_9` and are configured accordingly.The configuration is done in the `runtime.settings.js` file and should be set before the initial start of the framework;it is not intended to be changed during runtime
### Called by:
- [[clearing|service_clearing#method-retrieve]].retrieve()
- [[metering|service_metering#method-updateReading]].updateReading()
- [[tariff|service_tariff#method-setPrices]].setPrices()
- [[tariff|service_tariff#method-getPrices]].getPrices()

```mermaid
graph TD
   clearing.retrieve --> tariff.customLabels
   metering.updateReading --> tariff.customLabels
   tariff.setPrices --> tariff.customLabels
   tariff.getPrices --> tariff.customLabels
``` 


## Method setPrices
**Specify kWh price per tariff segment.**
The setPrices action allows setting a price per kilowatt-hour for each tariff segment within this environment for energy applications. You can retrieve the available tariff segments through the `tariff.customLabels` action. When setting prices, a price must be specified for each tariff segment using the internal labels `virtual_1` to `virtual_9`. Additionally, an optional time slice (epoch) can be provided to indicate from when the price information becomes valid
### Calls:
- [[tariff|service_tariff#method-customLabels]].customLabels()
- [[price_model|service_price_model#method-find]].find()
- [[price_model|service_price_model#method-remove]].remove()
- [[price_model|service_price_model#method-insert]].insert()

```mermaid
graph TD
   tariff.setPrices --> tariff.customLabels
   tariff.setPrices --> price_model.find
   tariff.setPrices --> price_model.remove
   tariff.setPrices --> price_model.insert
``` 


## Method getPrices
**Gives setup price infos of current environment.**
### Called by:
- [[clearing|service_clearing#method-commit]].commit()
- [[tariff|service_tariff#method-prices]].prices()

### Calls:
- [[price_model|service_price_model#method-find]].find()
- [[tariff|service_tariff#method-customLabels]].customLabels()
- [[price_model|service_price_model#method-find]].find()

```mermaid
graph TD
   clearing.commit --> tariff.getPrices
   tariff.prices --> tariff.getPrices
   tariff.getPrices --> price_model.find
   tariff.getPrices --> tariff.customLabels
   tariff.getPrices --> price_model.find
``` 


## Method listPrices
### Calls:
- [[price_model|service_price_model#method-find]].find()

```mermaid
graph TD
   tariff.listPrices --> price_model.find
``` 


## Method epochDuration
```mermaid
graph TD
``` 


## Method prices
**Gives combined labels and prices.**
### Calls:
- [[tariff|service_tariff#method-labels]].labels()
- [[tariff|service_tariff#method-getPrices]].getPrices()
- [[access|service_access#method-createTariffJWT]].createTariffJWT()

```mermaid
graph TD
   tariff.prices --> tariff.labels
   tariff.prices --> tariff.getPrices
   tariff.prices --> access.createTariffJWT
``` 


## Method labels
### Called by:
- [[settlement|service_settlement#method-retrieve]].retrieve()
- [[tariff|service_tariff#method-prices]].prices()

### Calls:
- [[tariff_model|service_tariff_model#method-find]].find()
- [[price_model|service_price_model#method-find]].find()
- [[tariff_model|service_tariff_model#method-insert]].insert()

```mermaid
graph TD
   settlement.retrieve --> tariff.labels
   tariff.prices --> tariff.labels
   tariff.labels --> tariff_model.find
   tariff.labels --> price_model.find
   tariff.labels --> tariff_model.insert
``` 

