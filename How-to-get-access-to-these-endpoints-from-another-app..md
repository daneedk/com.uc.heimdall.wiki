In order to get access to the API Endpoints from your app you will have to setup permission so your app is allowed to talk to Heimdall. You can do this by adding `homey:app:com.uc.heimdall` to the permissions in your app.json.


app.json

```
"permissions": [
    "homey:app:com.uc.heimdall"
  ]
```

Next you will have to set up the connection, you can do this in the `onInit()` in your app.js

app.js

```
class myApp extends Homey.app {
  async onInit() {
    this.heimdallApp = this.homey.api.getApiApp('com.uc.heimdall');

    .....
```
