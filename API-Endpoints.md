This page shows the different API endpoints existing, sorted by their controllers, which are divided by function.                         
Your end URL should look like this: `<server_domain_name or server_IP>/<endpoint>`

# [CheckController.cs](https://github.com/Pierouge/openchatroom-server/blob/main/OpenChatRoom/Controllers/CheckController.cs) (checks connection state)
## GET `check` (takes no parameter)
**RETURNS:** `OK (code 200)`                  
This endpoint is used to "ping" the server. It automatically replies with OK
## GET `check/{username}` (takes one parameter: string username)
**RETURNS:** `OK (code 200), UNAUTHORIZED (code 401)`                              
This endpoint is used to check if the user is connected. This means, either the user has an opened session, or has a valid refresh token. In the last case, the session and the refresh token will be refreshed. The endpoint replies with OK if the user is indeed logged in, or with UNAUTHORIZED if this is not the case.

# [CrossForgeryController.cs](https://github.com/Pierouge/openchatroom-server/blob/main/OpenChatRoom/Controllers/CrossForgeryController.cs) (Gives the user a CSRF token)
## GET `csrf/token` (takes no parameter)                 
**RETURNS:** `OK (code 200) WITH string csrfToken`                               
The endpoint is used to receive a CSRF token. It replies with OK and the token as a plain text body.

# [UserController.cs](https://github.com/Pierouge/openchatroom-server/blob/main/OpenChatRoom/Controllers/UserController.cs) (Controls the different user states)

