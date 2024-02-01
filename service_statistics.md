# Service: statistics

## Method overview
### Calls:
- [[debit_model|service_debit_model]].find()
- [[debit_model|service_debit_model]].find()
- [[clearing|service_clearing]].retrieve()

```mermaid
graph TD
   statistics.overview --> debit_model.find
   statistics.overview --> debit_model.find
   statistics.overview --> clearing.retrieve
``` 

