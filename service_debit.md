# debit

## Actions

### assets
#### Calls:
- [[debit_model|service_debit_model]].list()
- [[debit_model|service_debit_model]].find()


### open
**Outstanding (open) debits of given meter**
#### Calls:
- [[asset|service_asset]].get()
- [[debit_model|service_debit_model]].find()
- [[debit_model|service_debit_model]].find()


### delayed
#### Calls:
- [[debit_model|service_debit_model]].find()


### add
**Add line item to debit account**
Add a position to the next invoice of a client identified by meterId.
#### Calls:
- [[debit_model|service_debit_model]].find()
- [[debit_model|service_debit_model]].insert()
- [[debit_model|service_debit_model]].update()


### closeBilling
#### Calls:
- [[debit_model|service_debit_model]].find()
- [[metering|service_metering]].updateReading()
- [[metering|service_metering]].updateReading()
- [[clearing|service_clearing]].find()
- [[debit_model|service_debit_model]].remove()
- [[clearing|service_clearing]].commit()
- [[access|service_access]].createInvoiceJWT()
- [[invoice_model|service_invoice_model]].insert()

