In order to get access to the API Endpoints from your app you will have to setup permission so your app is allowed to talk to Heimdall. You can do this by adding `homey:app:com.uc.heimdall` to the permissions in your app.json.

(Examples are Homey SDKv3 versions)

**app.json**

```
"permissions": [
    "homey:app:com.uc.heimdall"
  ]
```

Next you will have to set up the connection, you can do this in the `onInit()` in your app.js

**app.js**

```
class myApp extends Homey.app {
  async onInit() {
    this.heimdallApp = this.homey.api.getApiApp('com.uc.heimdall');
    this.heimdall = [];

    .....
```

Now that you have created the `this.heimdallApp` object you can do the cool stuff like registering for events. The app you're looking for doesn't even have to be installed enabling you to be notified when it _is_ installed or uninstalled!

```
  this.heimdallApp
    .on('realtime', (result,detail) => {
      if ( result == "Surveillance Mode") {
        this.log("The Surveillance Mode is set to: " + detail);
      }
    })
    .on('install', result => {
      this.log('Heimdall is installed');
    })
    .on('uninstall', result => {
      this.log('Heimdall is uninstalled.');
    });
```

To make sure the Heimdall version on the users Homey is the correct version you will have to check that and set some information on the `this.heimdall` object to be used throughout your app
```
    await this.heimdallApp.getVersion()
      .then((result) => {
        var runningVersion = this.parseVersionString(result);
        var neededVersion = this.parseVersionString('2.1.0');
        if ( runningVersion.minor >= neededVersion.minor && runningVersion.patch >= neededVersion.patch ) {
          this.log("Heimdall found with correct version");
          this.heimdall.version = result;
          this.heimdall.valid = true;
          this.heimdall.apikey = Homey.env.APIKEY;
        } else {
          this.log("Heimdall found but incorrect version");
          this.heimdall.valid = false
        }
      })
      .catch((error) => {
        this.error('Heimdall.getVersion', error);
        this.heimdall.valid = false
      });
```

To make the above code work you'll need to have the following function available in your code
```
  parseVersionString(version) {
    if (typeof(version) != 'string') { return false; }
    var x = version.split('.');
    // parse from string or default to 0 if can't parse
    var maj = parseInt(x[0]) || 0;
    var min = parseInt(x[1]) || 0;
    var pat = parseInt(x[2]) || 0;
    return {
        major: maj,
        minor: min,
        patch: pat
    }
  }
```

After doing this `this.heimdallApp` will give you access to the API from your `app.js` and `this.homey.app.heimdallApp` will give you access from a `device.js` and `driver.js`
You can use `this.heimdall` and `this.homey.app.heimdall` to check availability, access the version number and access the API Key.



### GET

To access any of the GET Endpoints you will need code like this in your app
```
    if ( this.heimdall.valid ) {
      this.heimdallApp.get('/devices')
        .then((result) => console.log('Heimdall API devices: ', result))
        .catch((error) => this.error('Heimdall API error: ', error));
    }
```

### POST

To access any of the POST Endpoints you need an API Key. Requests made to a POST Endpoint that don't have a valid API Key will be dropped. To get a API Key for your app you can send me a Personal Message on the [Homey Community Forum](https://community.homey.app).

The code will have to look like this: 
```
      if ( this.heimdall.valid ) {
        let postBody = {          
          "APIKEY": this.heimdall.apikey,
          "actionReadable": <Action that will be displayed in Heimdall's log>,
          "action": <disarm, arm, partially_arm, enter, cancel, none>,
          "value": <pincode>,
          "rfidtag": <rfidtag>,
          "diagnostics": {
              "sourceApp": <your apps name>,
              "sourceFile": "drivers/<driver id>/device.js",
              "sourceDevice": this.getName()
          }
        }
        this.heimdallApp.post('/keypad/action',postBody)
          .then((result) => this.log('Heimdall API succes reply: ', result))
          .catch((error) => this.error('Heimdall API ERROR reply: ', error));
      }
```

For registering an RFID tag, please use the `addtag` endpoint instead of `action`:

```
        this.homey.app.heimdallApp.post('/keypad/addtag',postBody)
```

### API Key _IMPORTANT_

When using an API Key, please do not include it in your code! Create a file `env.json` like this

**env.json**
```
      { 
          "APIKEY": "this is the provided API key"
      }
```

and add that file to your `.gitignore` like this

**.gitignore**
```
env.json
```
so it doesn't get uploaded to GitHub. When running your app from the CLI or uploading it to the Athom Appstore the `env.json` file will be processed and kept hidden.

the information in `env.json` can be retrieved by accessing `Homey.env` so retrieving the APIKEY from the `env.json` example and storing it in `this.heimdall.apikey` will look like this

```
      this.heimdall.apikey = Homey.env.APIKEY;
```

For more information, see [The essential concepts of a Homey App](https://apps.developer.homey.app/the-basics/app)