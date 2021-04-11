Heimdall exposes some API Endpoints:

GET

`/devices`

`/zones`

`/state/:type`

POST

`/keypad/:type`

How to get access to these endpoints from another app.

In order to get access to the API Endpoints from your app you will have to setup permission

APP.JSON

`
"permissions": [
    "homey:app:com.uc.heimdall"
  ]
`