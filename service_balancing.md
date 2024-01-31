# balancing

## Actions

### assets
#### Calls:
- [[balance_settlements_active_model|service_balance_settlements_active_model]].list()
- [[balance_settlements_active_model|service_balance_settlements_active_model]].find()


### peers
#### Calls:
- [[asset|service_asset]].query()


### latestBalances
#### Calls:
- [[balance_settlements_active_model|service_balance_settlements_active_model]].find()
- [[balancing|service_balancing]].balance()


### statements
#### Calls:
- [[balancing|service_balancing]].getUpstream()
- [[statement_model|service_statement_model]].find()
- [[balancing_model|service_balancing_model]].find()


### getUpstream
#### Calls:
- [[asset|service_asset]].get()


### addSettlement
#### Calls:
- [[asset|service_asset]].get()
- [[asset|service_asset]].upsert()
- [[asset|service_asset]].upsert()
- [[balances_sealed_model|service_balances_sealed_model]].find()
- [[balances_sealed_model|service_balances_sealed_model]].find()
- [[balance_settlements_late_model|service_balance_settlements_late_model]].insert()
- [[balance_settlements_active_model|service_balance_settlements_active_model]].insert()
- [[balancing|service_balancing]].seal()


### decodeSeal

### isSealed
#### Calls:
- [[balances_sealed_model|service_balances_sealed_model]].find()


### balance
#### Calls:
- [[balances_sealed_model|service_balances_sealed_model]].find()
- [[balancing|service_balancing]].unsealedBalance()


### sealedBalance
#### Calls:
- [[balances_sealed_model|service_balances_sealed_model]].find()


### unsealedBalance
#### Calls:
- [[balances_sealed_model|service_balances_sealed_model]].find()
- [[balance_settlements_active_model|service_balance_settlements_active_model]].find()
- [[balancing|service_balancing]].getUpstream()
- [[meritorder|service_meritorder]].probeBalance()


### seal
#### Calls:
- [[balances_sealed_model|service_balances_sealed_model]].find()
- [[balancing|service_balancing]].unsealedBalance()
- [[balance_settlements_active_model|service_balance_settlements_active_model]].insert()
- [[balancing|service_balancing]].unsealedBalance()
- [[audit|service_audit]].requestApproval()
- [[meritorder|service_meritorder]].process()
- [[balances_sealed_model|service_balances_sealed_model]].insert()

