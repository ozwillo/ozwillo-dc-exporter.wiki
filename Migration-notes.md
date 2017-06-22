# Version 0.9.0

After the deployment and before starting the application, run this mongo command :

```
db.getCollection('dcModelMapping').update({}, {$set: {"isDeleted": false}}, false, true)
```


# Version 0.10.0

After the deployment and before starting the application, run this mongo command :

```
db.getCollection('dcModelMapping').find({ckanResourceId: {$exists: true}}).forEach(function(obj) { 
    obj.ckanResourceId = {csv: obj.ckanResourceId};
    db.dcModelMapping.save(obj);
});
```

# Version 0.11.0

After the deployement and before starting the application, run this mongo command :

```
var auditLogs = db.getCollection('synchronizerAuditLog');
auditLogs.copyTo('synchronizerAuditLogTemp');
var newAuditLogsTrue = auditLogs.update({ succeeded: true }, { $set: { status: "SUCCEEDED" } }, { multi: true });
var newAuditLogsFalse = auditLogs.update({ succeeded: false }, { $set: { status: "FAILED" } }, { multi: true });
var newAuditLogs = auditLogs.update({}, { $unset: { succeeded: "" } }, { multi: true });
```
Do some checks, if you want to rollback migration run:
```
db.getCollection('synchronizerAuditLogTemp').renameCollection("synchronizerAuditLog");
```
If everything is fine, delete the temporary Collection when you are ensure migration is successful

```
db.getCollection('synchronizerAuditLogTemp').drop();
```