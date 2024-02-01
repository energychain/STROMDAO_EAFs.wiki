# Service: asset

## Method upsert
**Update/Insert a profile fields.**
Sets or updates a profile fields.
### Called by:
- [[access|service_access#method-updateAssetMeta]].updateAssetMeta()
- [[balancing|service_balancing#method-addSettlement]].addSettlement()
- [[nextcloud|service_nextcloud#method-createAssetShare]].createAssetShare()

```mermaid
graph TD
   access.updateAssetMeta --> asset.upsert
   balancing.addSettlement --> asset.upsert
   nextcloud.createAssetShare --> asset.upsert
``` 


## Method get
**Get full profile of given assetId.**
### Called by:
- [[access|service_access#method-sharedFolder]].sharedFolder()
- [[access|service_access#method-getAssetMeta]].getAssetMeta()
- [[balancing|service_balancing#method-getUpstream]].getUpstream()
- [[balancing|service_balancing#method-addSettlement]].addSettlement()
- [[clearing|service_clearing#method-retrieve]].retrieve()
- [[debit|service_debit#method-open]].open()
- [[nextcloud|service_nextcloud#method-createAssetShare]].createAssetShare()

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
- [[balancing|service_balancing#method-peers]].peers()

```mermaid
graph TD
   balancing.peers --> asset.query
``` 


## Method find
**Native MongoDB find.**
```mermaid
graph TD
``` 

