# Service: loadprofile

## Method assets
### Calls:
- [[loadprofile_model|service_loadprofile_model]].find()

```mermaid
graph TD
   loadprofile.assets --> loadprofile_model.find
``` 


## Method addSettlement
### Called by:
- [[settlement|service_settlement]].retrieve()

### Calls:
- [[loadprofile_model|service_loadprofile_model]].find()
- [[loadprofile_model|service_loadprofile_model]].update()
- [[loadprofile_model|service_loadprofile_model]].insert()
- [[balancing|service_balancing]].addSettlement()

```mermaid
graph TD
   settlement.retrieve --> loadprofile.addSettlement
   loadprofile.addSettlement --> loadprofile_model.find
   loadprofile.addSettlement --> loadprofile_model.update
   loadprofile.addSettlement --> loadprofile_model.insert
   loadprofile.addSettlement --> balancing.addSettlement
``` 


## Method load
**Statistical Load Profile of all or specific meter for a timeframe.**
Returns array of epochs with its consumption and total consumption in timeframe of given meterId or all if no meterId is given.
### Called by:
- [[prediction|service_prediction]].x_epochs()

### Calls:
- [[loadprofile_model|service_loadprofile_model]].find()

```mermaid
graph TD
   prediction.x_epochs --> loadprofile.load
   loadprofile.load --> loadprofile_model.find
``` 

