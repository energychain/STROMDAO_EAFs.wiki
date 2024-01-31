# loadprofile

## Actions

### assets
#### Calls:
- [[loadprofile_model|service_loadprofile_model]].find()


### addSettlement
#### Calls:
- [[loadprofile_model|service_loadprofile_model]].find()
- [[loadprofile_model|service_loadprofile_model]].update()
- [[loadprofile_model|service_loadprofile_model]].insert()
- [[balancing|service_balancing]].addSettlement()


### load
**Statistical Load Profile of all or specific meter for a timeframe.**
Returns array of epochs with its consumption and total consumption in timeframe of given meterId or all if no meterId is given.
#### Calls:
- [[loadprofile_model|service_loadprofile_model]].find()

