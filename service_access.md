# Service: access

## Method settings
**Retrieve settings for example for client configuration.**
```mermaid
graph TD
``` 


## Method publicKey
**Retrieve public key of this instance.**
```mermaid
graph TD
``` 


## Method refresh
**Allows to refresh JWT of a metering token (extend time to expiration)**
### Calls:
- [[access|service_access]].verifySelf()
- [[access|service_access]].createConcentratorJWT()
- [[access|service_access]].createMeterJWT()

```mermaid
graph TD
   access.refresh --> access.verifySelf
   access.refresh --> access.createConcentratorJWT
   access.refresh --> access.createMeterJWT
``` 


## Method createMeterActivationCode
**Creates pre shared activation code for given meter**
### Calls:
- [[clientactivation|service_clientactivation]].find()
- [[clientactivation|service_clientactivation]].remove()
- [[access|service_access]].randomString()
- [[clientactivation|service_clientactivation]].insert()
- [[access|service_access]].createMeterJWT()

```mermaid
graph TD
   access.createMeterActivationCode --> clientactivation.find
   access.createMeterActivationCode --> clientactivation.remove
   access.createMeterActivationCode --> access.randomString
   access.createMeterActivationCode --> clientactivation.insert
   access.createMeterActivationCode --> access.createMeterJWT
``` 


## Method createMeterJWT
**Create Token to authorize external reading updates of meter**
### Called by:
- [[access|service_access]].refresh()
- [[access|service_access]].createMeterActivationCode()
- [[access|service_access]].activation()

```mermaid
graph TD
   access.refresh --> access.createMeterJWT
   access.createMeterActivationCode --> access.createMeterJWT
   access.activation --> access.createMeterJWT
``` 


## Method demo
**Create Token to authorize with demo user**
```mermaid
graph TD
``` 


## Method createReadingJWT
**Create Token to verify reading updates of this instance.**
### Called by:
- [[metering|service_metering]].updateReading()

```mermaid
graph TD
   metering.updateReading --> access.createReadingJWT
``` 


## Method createConcentratorJWT
**Create wildcard Token to authorize external reading updates of meter**
### Called by:
- [[access|service_access]].refresh()

```mermaid
graph TD
   access.refresh --> access.createConcentratorJWT
``` 


## Method randomString
**Creates a random String of given length.**
### Called by:
- [[access|service_access]].createMeterActivationCode()
- [[access|service_access]].activation()
- [[audit|service_audit]].requestApproval()
- [[contract|service_contract]].add()
- [[nextcloud|service_nextcloud]].createAssetShare()

```mermaid
graph TD
   access.createMeterActivationCode --> access.randomString
   access.activation --> access.randomString
   audit.requestApproval --> access.randomString
   contract.add --> access.randomString
   nextcloud.createAssetShare --> access.randomString
``` 


## Method activation
**Provides update token for automated meter readings.**
### Calls:
- [[clientactivation|service_clientactivation]].find()
- [[clientactivation|service_clientactivation]].remove()
- [[access|service_access]].randomString()
- [[clientactivation|service_clientactivation]].insert()
- [[access|service_access]].createMeterJWT()

```mermaid
graph TD
   access.activation --> clientactivation.find
   access.activation --> clientactivation.remove
   access.activation --> access.randomString
   access.activation --> clientactivation.insert
   access.activation --> access.createMeterJWT
``` 


## Method createTariffJWT
**Create Token to verify tariff labels of this instance.**
### Called by:
- [[tariff|service_tariff]].prices()

```mermaid
graph TD
   tariff.prices --> access.createTariffJWT
``` 


## Method createClearingJWT
**Create Token to verify clearings of this instance.**
### Called by:
- [[clearing|service_clearing]].commit()

```mermaid
graph TD
   clearing.commit --> access.createClearingJWT
``` 


## Method createInvoiceJWT
**Create Token to verify invoices of this instance.**
### Called by:
- [[debit|service_debit]].closeBilling()

```mermaid
graph TD
   debit.closeBilling --> access.createInvoiceJWT
``` 


## Method verifySelf
**Verify signing token is this instance.**
### Called by:
- [[access|service_access]].refresh()
- [[metering|service_metering]].updateReading()

```mermaid
graph TD
   access.refresh --> access.verifySelf
   metering.updateReading --> access.verifySelf
``` 


## Method updateAssetMeta
**Update client specific asset meta data.**
Use dot notation for nested fields (sub documents)
### Calls:
- [[asset|service_asset]].upsert()

```mermaid
graph TD
   access.updateAssetMeta --> asset.upsert
``` 


## Method sharedFolder
### Calls:
- [[nextcloud|service_nextcloud]].createAssetShare()
- [[asset|service_asset]].get()

```mermaid
graph TD
   access.sharedFolder --> nextcloud.createAssetShare
   access.sharedFolder --> asset.get
``` 


## Method getAssetMeta
**Retrieve Metadata of client specific asset.**
### Calls:
- [[asset|service_asset]].get()
- [[asset|service_asset]].get()
- [[asset|service_asset]].get()

```mermaid
graph TD
   access.getAssetMeta --> asset.get
   access.getAssetMeta --> asset.get
   access.getAssetMeta --> asset.get
``` 

