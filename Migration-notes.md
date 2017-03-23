# Version 0.9.0 (in development)

After the deployment and before starting the application, run this mongo command :

`db.getCollection('dcModelMapping').update({}, {$set: {"isDeleted": false}}, false, true)`