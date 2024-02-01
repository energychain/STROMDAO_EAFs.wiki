# Service: balancing

## Method assets
### Calls:
- [[balance_settlements_active_model|service_balance_settlements_active_model]].list()
- [[balance_settlements_active_model|service_balance_settlements_active_model]].find()

```mermaid
graph TD
   balancing.assets --> balance_settlements_active_model.list
   balancing.assets --> balance_settlements_active_model.find
``` 


## Method peers
### Calls:
- [[asset|service_asset]].query()

```mermaid
graph TD
   balancing.peers --> asset.query
``` 


## Method latestBalances
### Calls:
- [[balance_settlements_active_model|service_balance_settlements_active_model]].find()
- [[balancing|service_balancing]].balance()

```mermaid
graph TD
   balancing.latestBalances --> balance_settlements_active_model.find
   balancing.latestBalances --> balancing.balance
``` 


## Method statements
### Calls:
- [[balancing|service_balancing]].getUpstream()
- [[statement_model|service_statement_model]].find()
- [[balancing_model|service_balancing_model]].find()

```mermaid
graph TD
   balancing.statements --> balancing.getUpstream
   balancing.statements --> statement_model.find
   balancing.statements --> balancing_model.find
``` 


## Method getUpstream
### Called by:
- [[balancing|service_balancing]].statements()
- [[balancing|service_balancing]].unsealedBalance()

### Calls:
- [[asset|service_asset]].get()

```mermaid
graph TD
   balancing.statements --> balancing.getUpstream
   balancing.unsealedBalance --> balancing.getUpstream
   balancing.getUpstream --> asset.get
``` 


## Method addSettlement
### Called by:
- [[loadprofile|service_loadprofile]].addSettlement()

### Calls:
- [[asset|service_asset]].get()
- [[asset|service_asset]].upsert()
- [[asset|service_asset]].upsert()
- [[balances_sealed_model|service_balances_sealed_model]].find()
- [[balances_sealed_model|service_balances_sealed_model]].find()
- [[balance_settlements_late_model|service_balance_settlements_late_model]].insert()
- [[balance_settlements_active_model|service_balance_settlements_active_model]].insert()
- [[balancing|service_balancing]].seal()

```mermaid
graph TD
   loadprofile.addSettlement --> balancing.addSettlement
   balancing.addSettlement --> asset.get
   balancing.addSettlement --> asset.upsert
   balancing.addSettlement --> asset.upsert
   balancing.addSettlement --> balances_sealed_model.find
   balancing.addSettlement --> balances_sealed_model.find
   balancing.addSettlement --> balance_settlements_late_model.insert
   balancing.addSettlement --> balance_settlements_active_model.insert
   balancing.addSettlement --> balancing.seal
``` 


## Method decodeSeal
```mermaid
graph TD
``` 


## Method isSealed
### Called by:
- [[meritorder|service_meritorder]].probeBalance()

### Calls:
- [[balances_sealed_model|service_balances_sealed_model]].find()

```mermaid
graph TD
   meritorder.probeBalance --> balancing.isSealed
   balancing.isSealed --> balances_sealed_model.find
``` 


## Method balance
### Called by:
- [[balancing|service_balancing]].latestBalances()

### Calls:
- [[balances_sealed_model|service_balances_sealed_model]].find()
- [[balancing|service_balancing]].unsealedBalance()

```mermaid
graph TD
   balancing.latestBalances --> balancing.balance
   balancing.balance --> balances_sealed_model.find
   balancing.balance --> balancing.unsealedBalance
``` 


## Method sealedBalance
### Calls:
- [[balances_sealed_model|service_balances_sealed_model]].find()

```mermaid
graph TD
   balancing.sealedBalance --> balances_sealed_model.find
``` 


## Method unsealedBalance
### Called by:
- [[balancing|service_balancing]].balance()
- [[balancing|service_balancing]].seal()

### Calls:
- [[balances_sealed_model|service_balances_sealed_model]].find()
- [[balance_settlements_active_model|service_balance_settlements_active_model]].find()
- [[balancing|service_balancing]].getUpstream()
- [[meritorder|service_meritorder]].probeBalance()

```mermaid
graph TD
   balancing.balance --> balancing.unsealedBalance
   balancing.seal --> balancing.unsealedBalance
   balancing.unsealedBalance --> balances_sealed_model.find
   balancing.unsealedBalance --> balance_settlements_active_model.find
   balancing.unsealedBalance --> balancing.getUpstream
   balancing.unsealedBalance --> meritorder.probeBalance
``` 


## Method seal
### Called by:
- [[balancing|service_balancing]].addSettlement()

### Calls:
- [[balances_sealed_model|service_balances_sealed_model]].find()
- [[balancing|service_balancing]].unsealedBalance()
- [[balance_settlements_active_model|service_balance_settlements_active_model]].insert()
- [[balancing|service_balancing]].unsealedBalance()
- [[audit|service_audit]].requestApproval()
- [[meritorder|service_meritorder]].process()
- [[balances_sealed_model|service_balances_sealed_model]].insert()

```mermaid
graph TD
   balancing.addSettlement --> balancing.seal
   balancing.seal --> balances_sealed_model.find
   balancing.seal --> balancing.unsealedBalance
   balancing.seal --> balance_settlements_active_model.insert
   balancing.seal --> balancing.unsealedBalance
   balancing.seal --> audit.requestApproval
   balancing.seal --> meritorder.process
   balancing.seal --> balances_sealed_model.insert
``` 

