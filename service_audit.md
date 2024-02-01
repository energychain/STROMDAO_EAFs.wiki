# Service: audit

## Method requestApproval
### Called by:
- [[balancing|service_balancing#method-seal]].seal()

### Calls:
- [[auditrule_model|service_auditrule_model#method-find]].find()
- [[access|service_access#method-randomString]].randomString()
- [[audit_model|service_audit_model#method-insert]].insert()

```mermaid
graph TD
   balancing.seal --> audit.requestApproval
   audit.requestApproval --> auditrule_model.find
   audit.requestApproval --> access.randomString
   audit.requestApproval --> audit_model.insert
``` 

