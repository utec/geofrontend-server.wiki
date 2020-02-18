# What is /settings.json

Do you need to create .env manually and/or build your app for each environment (staging, prodution, etc) due to harcoded values in bundle file?


Geofrontend server will expose an endpoint /settings.json with values ready to use as your properties or configurations file.

```json
{
  "status": 200,
  "message": "success",
  "content": {
    "session": {
      "user": "jane"
    },
    "settings": {
      "someToken": null,
      "employeeApi": {
        "baseUrl": "https://employee-api.acme.com"
      },
      "cdn": {
        "baseUrl": "https://cdn.acme.com"
      },
      "welcomeMessage": "Welcome to acme web",
      "backgroundColor": "#4884157",
      "etc": "etc"
    }
  }
}
```

**session** values comes from your security plugin and  **settings** from `"frontend": {}` in your application.json

Your app (vue, react, angular, jquery, etc) must consume this endpoint in an **early line** in order to pass the configuration and session values to the entire application (js files)

# How get /settings.json

In real scenario, if your GeoFrontend server is deployed as www.acme.com, settings url will be www.acme.com/settings.json. You can use [microfrontend-tools](https://github.com/utec/microfrontend-tools) to get the exact settings url no matter if ip:port or domain is used.

```js
var urlHelper = new microfrontendTools.UrlHelper();
var domain = urlHelper.getLocationBasePath();
var settingsUrl = domain+"/settings.json";
```

# Before anything

Remember to consume this endpoint in your first javascript module. Settings endpoint return "settings" values of your app. For example if your app needs to get data from some api, the url of this api will be required. Settings endpoint must be return the api url before of your ajax request.

# React sample

We can see in this snippet how consume /settings.json endpoint and aftet that, **start react code**

```js
var settingsUrl = "http://myapp.com/settings.json";
axios.get(settingsUrl).then(response => response.data)
.then((data) => {

  localStorage.setItem('config', JSON.stringify(data.content));
  //localStorage.getItem('config') could be used in any moment to
  //get settings like url apis, etc

  const App = () => (
    <Provider store={store}>
    <MuiThemeProvider theme={theme}>
      <AppRouter />
    </MuiThemeProvider>
    </Provider>
  );

  store.dispatch(logout());
  render(<App />, document.getElementById('app'));
});
```
