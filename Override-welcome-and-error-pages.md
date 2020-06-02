In order to override the default pages welcome and error, you could use a third parameter called **-pages**:

| Argument  | Description  |
|---|---|
| -config  | Absolute or relative path of application.json  |
| -bundle  | Absolute or relative path of the folder where builded assets are created (npm run build)|
-pages | Local folder containing two files: welcome.ejs and error.ejs

To configure a folder containing two files: welcome.ejs and error.ejs

Required files, are here:

https://github.com/utec/geofrontend-server/tree/master/pages/common

# Steps


- Create a folder, something like: **geofront_override_pages**
- Put welcome.ejs and error.ejs in this folder
- Add **-pages** to your package.json start script:

```
"start": "geofrontend-server -config=./application.json -bundle=./dist -pages=./geofront_override_pages",
```

# Global considerations

- This file using ejs as template parser with nodejs. Must end with .ejs
- Inside of these files you can set any html code but without references to local disk files: css, js, etc. 
- Your html must be auto-sufficient (embebed css, js, images base64) or host this resources in some public http resource

# welcome.ejs considerations

Could have any html but, sign button must invoke this href: 

- /signin


# error.ejs considerations

Could have any html but, it would be appreciated for your support team, show the error unique id with this snippet:

```
<% if (typeof request_id !== undefined && request_id!= "") { %>
  <p>&mdash; Ticket: <%= request_id %></p>
<% } %>
```