# Service: contract

## Method process
### Called by:
- [[meritorder|service_meritorder]].process()

### Calls:
- [[contract_model|service_contract_model]].find()
- [[contract_model|service_contract_model]].update()

```mermaid
graph TD
   meritorder.process --> contract.process
   contract.process --> contract_model.find
   contract.process --> contract_model.update
``` 


## Method add
### Calls:
- [[access|service_access]].randomString()
- [[contract_model|service_contract_model]].insert()
- [[meritorder|service_meritorder]].set()

```mermaid
graph TD
   contract.add --> access.randomString
   contract.add --> contract_model.insert
   contract.add --> meritorder.set
``` 

