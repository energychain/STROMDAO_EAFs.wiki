# Service: contract

## Method process
### Called by:
- [[meritorder|service_meritorder#method-process]].process()

### Calls:
- [[contract_model|service_contract_model#method-find]].find()
- [[contract_model|service_contract_model#method-update]].update()

```mermaid
graph TD
   meritorder.process --> contract.process
   contract.process --> contract_model.find
   contract.process --> contract_model.update
``` 


## Method add
### Calls:
- [[access|service_access#method-randomString]].randomString()
- [[contract_model|service_contract_model#method-insert]].insert()
- [[meritorder|service_meritorder#method-set]].set()

```mermaid
graph TD
   contract.add --> access.randomString
   contract.add --> contract_model.insert
   contract.add --> meritorder.set
``` 

