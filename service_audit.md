# Service: audit

## Method requestApproval
### Called by:
- [[balancing|service_balancing]].seal()

### Calls:
- [[auditrule_model|service_auditrule_model]].find()
- [[access|service_access]].randomString()
- [[audit_model|service_audit_model]].insert()

```mermaid
graph TD
   balancing.seal --> audit.requestApproval
   audit.requestApproval --> auditrule_model.find
   audit.requestApproval --> access.randomString
   audit.requestApproval --> audit_model.insert
``` 

