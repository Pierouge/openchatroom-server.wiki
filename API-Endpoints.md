This page shows the different API endpoints existing, sorted by their controllers, which are divided by function.                         
Your end URL should look like this: `<server_domain_name or server_IP>/<endpoint>`

# CheckController.cs (checks connection state)
## GET `check` (takes no parameter)
**RETURNS:** `OK (code 200)`                  
This endpoint is used to "ping" the server. It automatically replies with OK
## GET `check/{username}` (takes one parameter: string username)
**RETURNS:** `OK (code 200), UNAUTHORIZED (code 401)`                              
This endpoint is used to check if the user is connected. This means, either the user has an opened session, or has a valid refresh token. In the last case, the session and the refresh token will be refreshed. The endpoint replies with OK if the user is indeed logged in, or with UNAUTHORIZED if this is not the case.
