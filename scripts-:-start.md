In order to use the geofrontend, you must add the classic start script in your package.json

```json
"scripts": {
  "start": "geofrontend-server -config=./application.json -bundle=./public"
}
```

| Argument  | Description  |
|---|---|
| -config  | Absolute or relative path of application.json  |
| -bundle  | Absolute or relative path of the folder where builded assets of your client-side app are created (npm run build)|
| -pages  | Absolute or relative path of folder with custom error.ejs and welcome.ejs  |
