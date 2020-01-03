Welcome to the vertx-location-microservice wiki!
Its implementation of vertx microservice with kafka as communcation service
How to communicate:

## Get location
you can get information about a location if you send a message to **TimelapseGetLoc** topic in this format:
String key: timelapse id
Value:null

Responce will be sent to **LocResp** topic, if succeeded. If failed, error description will be sent to **LocStatus** topic

## Put location
you can put location to db if you send a message to **TimelapsePutLoc** topic in format:
String key: timelapse id
String (or json) Value: {latitude:double, longitude:double}
Information about location (city and country) will be automatically added and you will get a status of your query in **LocStatus** topic (success or error descriprtion) && this information with location id will be added to **SearchPut** topic for elastic search purposes (key:id, value:{String:city, String:country})


## Delete location
you can put location to db if you send a message to **TimelapseDelLoc** topic in format:
String key: timelapse id
Value:null
status of your query will be produced in **LocStatus** topic (OK or error descriprtion) 