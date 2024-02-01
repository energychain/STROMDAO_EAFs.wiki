# Service: prediction

## Method normalize
### Called by:
- [[prediction|service_prediction#method-epoch_of_day]].epoch_of_day()
- [[prediction|service_prediction#method-x_epochs]].x_epochs()

```mermaid
graph TD
   prediction.epoch_of_day --> prediction.normalize
   prediction.x_epochs --> prediction.normalize
``` 


## Method epoch_of_day
### Called by:
- [[prediction|service_prediction#method-epoch_of_day]].epoch_of_day()

### Calls:
- [[loadprofile_model|service_loadprofile_model#method-find]].find()
- [[prediction|service_prediction#method-normalize]].normalize()
- [[prediction|service_prediction#method-epoch_of_day]].epoch_of_day()

```mermaid
graph TD
   prediction.epoch_of_day --> prediction.epoch_of_day
   prediction.epoch_of_day --> loadprofile_model.find
   prediction.epoch_of_day --> prediction.normalize
   prediction.epoch_of_day --> prediction.epoch_of_day
``` 


## Method x_epochs
**Simple machine learing based prediction of next epochs consumption**
The method operates by examining the consumption history of a meter during past epochs. An epoch in this context is defined as a distinct period during which energy consumption is measured and associated with a dynamic tariff. By assessing how much electricity was consumed during these previous intervals, the method constructs a model to forecast future usage. Limitation: Requires a sequence of readings without gaps.
### Called by:
- [[prediction|service_prediction#method-x_epochs]].x_epochs()

### Calls:
- [[loadprofile|service_loadprofile#method-load]].load()
- [[prediction|service_prediction#method-normalize]].normalize()
- [[prediction|service_prediction#method-normalize]].normalize()
- [[prediction|service_prediction#method-x_epochs]].x_epochs()

```mermaid
graph TD
   prediction.x_epochs --> prediction.x_epochs
   prediction.x_epochs --> loadprofile.load
   prediction.x_epochs --> prediction.normalize
   prediction.x_epochs --> prediction.normalize
   prediction.x_epochs --> prediction.x_epochs
``` 

