# Service: meritorder

## Method get
### Calls:
- [[meritorder_model|service_meritorder_model]].find()

```mermaid
graph TD
   meritorder.get --> meritorder_model.find
``` 


## Method set
### Called by:
- [[contract|service_contract]].add()

### Calls:
- [[meritorder_model|service_meritorder_model]].find()
- [[meritorder_model|service_meritorder_model]].insert()
- [[meritorder_model|service_meritorder_model]].update()

```mermaid
graph TD
   contract.add --> meritorder.set
   meritorder.set --> meritorder_model.find
   meritorder.set --> meritorder_model.insert
   meritorder.set --> meritorder_model.update
``` 


## Method probeBalance
### Called by:
- [[balancing|service_balancing]].unsealedBalance()

### Calls:
- [[meritorder_model|service_meritorder_model]].find()
- [[balancing|service_balancing]].isSealed()
- [[balancing|service_balancing]].isSealed()
- [[balancing|service_balancing]].isSealed()

```mermaid
graph TD
   balancing.unsealedBalance --> meritorder.probeBalance
   meritorder.probeBalance --> meritorder_model.find
   meritorder.probeBalance --> balancing.isSealed
   meritorder.probeBalance --> balancing.isSealed
   meritorder.probeBalance --> balancing.isSealed
``` 


## Method process
### Called by:
- [[balancing|service_balancing]].seal()

### Calls:
- [[meritorder_model|service_meritorder_model]].find()
- [[contract|service_contract]].process()
- [[balance_settlements_active_model|service_balance_settlements_active_model]].insert()

```mermaid
graph TD
   balancing.seal --> meritorder.process
   meritorder.process --> meritorder_model.find
   meritorder.process --> contract.process
   meritorder.process --> balance_settlements_active_model.insert
``` 

