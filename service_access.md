# access

## Actions

### settings
**Retrieve settings for example for client configuration.**

### publicKey
**Retrieve public key of this instance.**

### refresh
**Allows to refresh JWT of a metering token (extend time to expiration)**
#### Calls:
- [[access|service_access]].verifySelf()
- [[access|service_access]].createConcentratorJWT()
- [[access|service_access]].createMeterJWT()


### createMeterActivationCode
**Creates pre shared activation code for given meter**
#### Calls:
- [[clientactivation|service_clientactivation]].find()
- [[clientactivation|service_clientactivation]].remove()
- [[access|service_access]].randomString()
- [[clientactivation|service_clientactivation]].insert()
- [[access|service_access]].createMeterJWT()


### createMeterJWT
**Create Token to authorize external reading updates of meter**

### demo
**Create Token to authorize with demo user**

### createReadingJWT
**Create Token to verify reading updates of this instance.**

### createConcentratorJWT
**Create wildcard Token to authorize external reading updates of meter**

### randomString
**Creates a random String of given length.**

### activation
**Provides update token for automated meter readings.**
#### Calls:
- [[clientactivation|service_clientactivation]].find()
- [[clientactivation|service_clientactivation]].remove()
- [[access|service_access]].randomString()
- [[clientactivation|service_clientactivation]].insert()
- [[access|service_access]].createMeterJWT()


### createTariffJWT
**Create Token to verify tariff labels of this instance.**

### createClearingJWT
**Create Token to verify clearings of this instance.**

### createInvoiceJWT
**Create Token to verify invoices of this instance.**

### verifySelf
**Verify signing token is this instance.**

### updateAssetMeta
**Update client specific asset meta data.**
Use dot notation for nested fields (sub documents)
#### Calls:
- [[asset|service_asset]].upsert()


### sharedFolder
#### Calls:
- [[nextcloud|service_nextcloud]].createAssetShare()
- [[asset|service_asset]].get()


### getAssetMeta
**Retrieve Metadata of client specific asset.**
#### Calls:
- [[asset|service_asset]].get()
- [[asset|service_asset]].get()
- [[asset|service_asset]].get()

