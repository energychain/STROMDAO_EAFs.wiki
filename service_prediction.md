# prediction

## Actions

### normalize

### epoch_of_day
#### Calls:
- [[loadprofile_model|service_loadprofile_model]].find()
- [[prediction|service_prediction]].normalize()
- [[prediction|service_prediction]].epoch_of_day()


### x_epochs
**Simple machine learing based prediction of next epochs consumption**
The method operates by examining the consumption history of a meter during past epochs. An epoch in this context is defined as a distinct period during which energy consumption is measured and associated with a dynamic tariff. By assessing how much electricity was consumed during these previous intervals, the method constructs a model to forecast future usage. Limitation: Requires a sequence of readings without gaps.
#### Calls:
- [[loadprofile|service_loadprofile]].load()
- [[prediction|service_prediction]].normalize()
- [[prediction|service_prediction]].normalize()
- [[prediction|service_prediction]].x_epochs()

