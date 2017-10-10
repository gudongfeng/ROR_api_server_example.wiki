## Tutor needs to subscribe the tutor channel to be notified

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

ws.onmessage = function(e) {
  var res = JSON.parse(e.data);
  if (res.identifier && res.message) {
    console.log(res.message);
  }
};
```
> Note: `<tutor-token>` can be generated according to the api [authenticate tutor](http://talk.gdf.name:3000/api_doc/root/authentication/authenticate_tutor.en.html)

## Tutor accept/decline the request

```Javascript
var token = <tutor-token>;
var options = {
    headers: {
        "Authorization" : "JWT " + token
    }
};
const ws = new WebSocket("ws://localhost:3000/cable?type=tutor", options);
var accept = {"command":"message",
              "identifier":"{\"channel\":\"TutorChannel\"}",
              "data":"{\"action\":\"response\", \"response\":\"accept\", \"message\":{\"student_id\":1,\"plan_id\":1}}"};
ws.send(JSON.stringify(accept));
```
> Note: change the `accept` to `decline` to decline the request