This page demonstrates the main function of this project.

## Setup
1. Start the server `rails s`
2. Start the sidekiq `sidekiq`
3. Acquire student [token](https://github.com/frankgu/ROR_api_server_example/blob/master/app/cable_client/appointment.js#L78) by [API](http://talk.gdf.name:3000/api_doc/root/authentication/authenticate_student.en.html)
4. Acquire tutor [token](https://github.com/frankgu/ROR_api_server_example/blob/master/app/cable_client/appointment.js#L91) by [API](http://talk.gdf.name:3000/api_doc/root/authentication/authenticate_tutor.en.html)

## Main process
1. Tutor goes online and subscribes to tutor channel, ready to answer the student request.

   ```Bash
   # Open a terminal, keep the terminal running
   # Inside `./app/cable_client` folder
   ...$ node appointment.js a 
   ...> ? accept or decline? .. DEBUG: Subscribe to the Tutor channel
   ```

2. Student subscribes to student channel and makes a request.

   ```Bash
   # Open a new tab, keep the terminal running
   # Inside `./app/cable_client` folder
   ...$ node appointment.js r
   ...> ? Enter plan id (1, 2 or 3) .. DEBUG: Subscribe to the Student channel
   ...> ? Enter plan id (1, 2 or 3) .. 1
   ...> DEBUG: Send appointment request
   ```
   > (Optional) Student can also cancel the request by typing `c`: `...>? Choose an option (e: extend call, c: cancel request) .. c`

3. Tutor receives and accepts the request

   ```Bash
   # In the terminal that we open in Step 1
   ...$ node appointment.js a 
   ...> ? accept or decline? .. DEBUG: Subscribe to the Tutor channel
   ...> DEBUG: {"type":"comming_request","message":{"student_id":1,"plan_id":1}}
   ...> ? accept or decline? .. accept
   ```
   > (Optional) Student can extend the call after Step 3 by typing `e` in the terminal that we open in Step 2.

4. Both terminals will receive the following message.

   ```Bash
   ...> DEBUG: {"type":"notification","message":"conference room will start in 30 seconds"}
   ```

5. After 30 seconds, both terminals will receive the token and room name for video conference.

   ```Bash
   ...> DEBUG: {"type":"join_conference","message":{"token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiIsImN0eSI6InR3aWxpby1mcGE7dj0xIn0.eyJqdGkiOiJTSzBkNDNmYWIyMGY3ZjRjNDJlNjAxYWNlOGJmMjQwNzZjLTE1MDgwMjgyODkiLCJncmFudHMiOnsiaWRlbnRpdHkiOiJkYzVmMDQ4OWJkZjhlNmYzZWU0NjQyZGIzY2UxN2RkZTE1MDQwMzg4N2E0MzE1MTQwZjI0OWIzMjkyZDVkNWIyZDg0NjExZDNiZjQ2MTAxY2FiMDMzYTk4ZDcyODlkZTUzODBlY2VhOWMyNTlkYzAyOGRhMDk1YWRjYjFkMjkyOSIsInZpZGVvIjp7InJvb20iOiJvYXVtZ2lubnRxaHF2YWV5YnVhcW5sbXd4eGFxdnhjc2N0d2ZnemVsYWtjZHFnam1pcCJ9fSwiaXNzIjoiU0swZDQzZmFiMjBmN2Y0YzQyZTYwMWFjZThiZjI0MDc2YyIsIm5iZiI6MTUwODAyODI4OSwiZXhwIjoxNTA4MDMxODg5LCJzdWIiOiJBQzk2NGRjZGM3MDFjYzA5ZGIxYTg1MDQxZDY1ZmI4MGIyIn0.QOluP8zpf51daGhtwiIe8QpuRpLIrMQjIqyh98tREgg","room_name":"oaumginntqhqvaeybuaqnlmwxxaqvxcsctwfgzelakcdqgjmip"}}
   ```
6. Use the `token` and `room name` information to join the video conference room.

   - Inside `./app/cable_client/join_room` folder, open `index.html`.
   - Input the `room_name` and `token` then click `join room` button.
   - Wait for the connection to the video conference room.
   - Page example:
     ![Picture](https://raw.githubusercontent.com/frankgu/ROR_api_server_example/master/pics/join_room.png)

7. Video conference room will automatically end in several minutes depends on your setting in `./config/settings.yml : call_length_plan_<plan_id>` and the `plan_id` you choose.

8. 1 minute before conference room end, server will send notification to both terminals.
 
   ```Bash
   ...> DEBUG: {"type":"notification","message":"conference room will end in 60 seconds"}
   ```

9. Conference room end.

   ```Bash
   ...> DEBUG: {"type":"notification","message":"conference room has been terminated"}
   ```

## Terminal example in the main process.

1. Terminal in step 1.
  ![](https://github.com/frankgu/ROR_api_server_example/blob/master/pics/tutor_answer.png)
  

2. Terminal in step 2.
  ![](https://raw.githubusercontent.com/frankgu/ROR_api_server_example/master/pics/student_request.png)
