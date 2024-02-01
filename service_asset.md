# Service: asset

## Method upsert
**Update/Insert a profile fields.**
Sets or updates a profile fields.
### Called by:
- [[access|service_access]].updateAssetMeta()
- [[balancing|service_balancing]].addSettlement()
- [[nextcloud|service_nextcloud]].createAssetShare()

```mermaid
graph TD
   access.updateAssetMeta --> asset.upsert
   balancing.addSettlement --> asset.upsert
   nextcloud.createAssetShare --> asset.upsert
``` 


## Method get
**Get full profile of given assetId.**
### Called by:
- [[access|service_access]].sharedFolder()
- [[access|service_access]].getAssetMeta()
- [[balancing|service_balancing]].getUpstream()
- [[balancing|service_balancing]].addSettlement()
- [[clearing|service_clearing]].retrieve()
- [[debit|service_debit]].open()
- [[nextcloud|service_nextcloud]].createAssetShare()

```mermaid
graph TD
   access.sharedFolder --> asset.get
   access.getAssetMeta --> asset.get
   balancing.getUpstream --> asset.get
   balancing.addSettlement --> asset.get
   clearing.retrieve --> asset.get
   debit.open --> asset.get
   nextcloud.createAssetShare --> asset.get
``` 


## Method query
**Native MongoDB find.**
### Called by:
- [[balancing|service_balancing]].peers()

```mermaid
graph TD
   balancing.peers --> asset.query
``` 


## Method find
**Native MongoDB find.**
```mermaid
graph TD
``` 

