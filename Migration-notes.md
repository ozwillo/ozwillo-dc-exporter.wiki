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