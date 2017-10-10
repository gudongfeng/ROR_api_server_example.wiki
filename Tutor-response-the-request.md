## Tutor needs to subscribe the tutor channel before making a request

```Javascript
const WebSocket = require('ws');

var token = <tutor-token>;
var options = {
    headers: {
        "Authorization" : "JWT " + token
    }
};

const ws = new WebSocket("ws://localhost:3000/cable?type=tutor", options);

var tutor_subscribe = {"command":"subscribe",
                       "identifier":"{\"channel\":\"TutorChannel\"}"};

ws.onopen = function() {
  ws.send(JSON.stringify(tutor_subscribe));
};
```
> Note: `<tutor-token>` can be generated according to the api [authenticate tutor](http://talk.gdf.name:3000/api_doc/root/authentication/authenticate_tutor.en.html)
