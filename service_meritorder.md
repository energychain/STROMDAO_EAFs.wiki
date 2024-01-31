# meritorder

## Actions

### get
#### Calls:
- [[meritorder_model|service_meritorder_model]].find()


### set
#### Calls:
- [[meritorder_model|service_meritorder_model]].find()
- [[meritorder_model|service_meritorder_model]].insert()
- [[meritorder_model|service_meritorder_model]].update()


### probeBalance
#### Calls:
- [[meritorder_model|service_meritorder_model]].find()
- [[balancing|service_balancing]].isSealed()
- [[balancing|service_balancing]].isSealed()
- [[balancing|service_balancing]].isSealed()


### process
#### Calls:
- [[meritorder_model|service_meritorder_model]].find()
- [[contract|service_contract]].process()
- [[balance_settlements_active_model|service_balance_settlements_active_model]].insert()

