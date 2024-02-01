# Service: nextcloud

## Method createAssetShare
### Called by:
- [[access|service_access]].sharedFolder()

### Calls:
- [[asset|service_asset]].get()
- [[access|service_access]].randomString()
- [[asset|service_asset]].upsert()

```mermaid
graph TD
   access.sharedFolder --> nextcloud.createAssetShare
   nextcloud.createAssetShare --> asset.get
   nextcloud.createAssetShare --> access.randomString
   nextcloud.createAssetShare --> asset.upsert
``` 

