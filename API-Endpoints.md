Heimdall exposes several API Endpoints, both GET and POST.

### GET

GET Endpoints are publicly available

***

```
/devices
```
This Endpoint will return all devices in JSON format


***

```
/zones
```

This Endpoint will return all zones in JSON format


***

```
/state/:type
```
This Endpoint will return the state of the `:type` you provide, options are
```
   /state/surveillance
   /state/alarm
```


***

### POST

POST Endpoints require the use of an API Key

***

```
/keypad/:type
```

***



