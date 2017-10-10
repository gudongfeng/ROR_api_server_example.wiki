This page shows how student makes an appointment request to tutor.

## Student needs to subscribe the student channel before making a request
   
   ```Javascript
   // Javascript example shows student subscribe to the student channel
   const WebSocket = require('ws');
   var token = <student-token>;
   var options = {
     headers: {
       "Authorization" : "JWT " + token
     }
   };
   const ws = new WebSocket("ws://localhost:3000/cable?type=student", options);
   var subscribe = {"command":"subscribe",
                    "identifier":"{\"channel\":\"StudentChannel\"}"};
   ws.onopen = function() {
     ws.send(JSON.stringify(subscribe));
   };
   ```

> Note: `<student-token>` can be generated according to the api [authenticate student](http://talk.gdf.name:3000/api_doc/root/authentication/authenticate_student.en.html)

## Student make a request

   ```Javascript
   const ws = new WebSocket("ws://localhost:3000/cable?type=student", options);
   ...
   // subscribe the student channel first
   ...
   var request = {"command":"message",
                  "identifier":"{\"channel\":\"StudentChannel\"}",
                  "data":"{\"action\":\"request\",\"plan_id\":1}"};
   ws.send(JSON.stringify(request));
   ```

## WebSocket subscribe to the message from server

   ```Javascript
   const ws = new WebSocket("ws://localhost:3000/cable?type=student", options);
   ...
   // subscribe the student channel first
   ...
   ws.onmessage = function(e) {
     var res = JSON.parse(e.data);
     if (res.identifier && res.message) {
       console.log(res.message);
     }
   };
   ```