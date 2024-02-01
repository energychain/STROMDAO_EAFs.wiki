# Service: loadprofile

## Method assets
### Calls:
- [[loadprofile_model|service_loadprofile_model#method-find]].find()

```mermaid
graph TD
   loadprofile.assets --> loadprofile_model.find
``` 


## Method addSettlement
### Called by:
- [[settlement|service_settlement#method-retrieve]].retrieve()

### Calls:
- [[loadprofile_model|service_loadprofile_model#method-find]].find()
- [[loadprofile_model|service_loadprofile_model#method-update]].update()
- [[loadprofile_model|service_loadprofile_model#method-insert]].insert()
- [[balancing|service_balancing#method-addSettlement]].addSettlement()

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
- [[prediction|service_prediction#method-x_epochs]].x_epochs()

### Calls:
- [[loadprofile_model|service_loadprofile_model#method-find]].find()

```mermaid
graph TD
   prediction.x_epochs --> loadprofile.load
   loadprofile.load --> loadprofile_model.find
``` 

