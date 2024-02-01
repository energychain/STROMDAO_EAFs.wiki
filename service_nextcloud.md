# Service: nextcloud

## Method createAssetShare
### Called by:
- [[access|service_access#method-sharedFolder]].sharedFolder()

### Calls:
- [[asset|service_asset#method-get]].get()
- [[access|service_access#method-randomString]].randomString()
- [[asset|service_asset#method-upsert]].upsert()

```mermaid
graph TD
   access.sharedFolder --> nextcloud.createAssetShare
   nextcloud.createAssetShare --> asset.get
   nextcloud.createAssetShare --> access.randomString
   nextcloud.createAssetShare --> asset.upsert
``` 

