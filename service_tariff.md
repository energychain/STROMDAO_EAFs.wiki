# tariff

## Actions

### customLabels
**Provides user-defined labels for instance-specific tariff segments**
The customLabels action related to tariffs provides custom labels for the tariff segments in an instance.These are mapped to correspond with the specific use case, such as representing tariffs like `peak` and `off-peak`.The internal identifiers range from `virtual_1` to `virtual_9` and are configured accordingly.The configuration is done in the `runtime.settings.js` file and should be set before the initial start of the framework;it is not intended to be changed during runtime

### setPrices
**Specify kWh price per tariff segment.**
The setPrices action allows setting a price per kilowatt-hour for each tariff segment within this environment for energy applications. You can retrieve the available tariff segments through the `tariff.customLabels` action. When setting prices, a price must be specified for each tariff segment using the internal labels `virtual_1` to `virtual_9`. Additionally, an optional time slice (epoch) can be provided to indicate from when the price information becomes valid
#### Calls:
- [[tariff|service_tariff]].customLabels()
- [[price_model|service_price_model]].find()
- [[price_model|service_price_model]].remove()
- [[price_model|service_price_model]].insert()


### getPrices
**Gives setup price infos of current environment.**
#### Calls:
- [[price_model|service_price_model]].find()
- [[tariff|service_tariff]].customLabels()
- [[price_model|service_price_model]].find()


### listPrices
#### Calls:
- [[price_model|service_price_model]].find()


### epochDuration

### prices
**Gives combined labels and prices.**
#### Calls:
- [[tariff|service_tariff]].labels()
- [[tariff|service_tariff]].getPrices()
- [[access|service_access]].createTariffJWT()


### labels
#### Calls:
- [[tariff_model|service_tariff_model]].find()
- [[price_model|service_price_model]].find()
- [[tariff_model|service_tariff_model]].insert()

