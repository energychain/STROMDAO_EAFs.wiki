# Service: debit

## Method assets
### Calls:
- [[debit_model|service_debit_model#method-list]].list()
- [[debit_model|service_debit_model#method-find]].find()

```mermaid
graph TD
   debit.assets --> debit_model.list
   debit.assets --> debit_model.find
``` 


## Method open
**Outstanding (open) debits of given meter**
### Calls:
- [[asset|service_asset#method-get]].get()
- [[debit_model|service_debit_model#method-find]].find()
- [[debit_model|service_debit_model#method-find]].find()

```mermaid
graph TD
   debit.open --> asset.get
   debit.open --> debit_model.find
   debit.open --> debit_model.find
``` 


## Method delayed
### Calls:
- [[debit_model|service_debit_model#method-find]].find()

```mermaid
graph TD
   debit.delayed --> debit_model.find
``` 


## Method add
**Add line item to debit account**
Add a position to the next invoice of a client identified by meterId.
### Called by:
- [[clearing|service_clearing#method-commit]].commit()

### Calls:
- [[debit_model|service_debit_model#method-find]].find()
- [[debit_model|service_debit_model#method-insert]].insert()
- [[debit_model|service_debit_model#method-update]].update()

```mermaid
graph TD
   clearing.commit --> debit.add
   debit.add --> debit_model.find
   debit.add --> debit_model.insert
   debit.add --> debit_model.update
``` 


## Method closeBilling
### Called by:
- [[clearing|service_clearing#method-commit]].commit()

### Calls:
- [[debit_model|service_debit_model#method-find]].find()
- [[metering|service_metering#method-updateReading]].updateReading()
- [[metering|service_metering#method-updateReading]].updateReading()
- [[clearing|service_clearing#method-find]].find()
- [[debit_model|service_debit_model#method-remove]].remove()
- [[clearing|service_clearing#method-commit]].commit()
- [[access|service_access#method-createInvoiceJWT]].createInvoiceJWT()
- [[invoice_model|service_invoice_model#method-insert]].insert()

```mermaid
graph TD
   clearing.commit --> debit.closeBilling
   debit.closeBilling --> debit_model.find
   debit.closeBilling --> metering.updateReading
   debit.closeBilling --> metering.updateReading
   debit.closeBilling --> clearing.find
   debit.closeBilling --> debit_model.remove
   debit.closeBilling --> clearing.commit
   debit.closeBilling --> access.createInvoiceJWT
   debit.closeBilling --> invoice_model.insert
``` 

