This page shows the different API endpoints existing, sorted by their controllers.                         
Your end URL should look like this: `<server_domain_name or server_IP>/<endpoint>`
                                    
**NOTE:** If a BAD_REQUEST return is not explained, it means that it is only sent if the request was not formatted correctly OR if the request is missing a correct CSRF token to be executed. The `UNAUTHORIZED` responses are mainly used when the user is not logged in, and with `FORBIDDEN` if the user is logged in, but does not have access to the endpoint with the given parameters.

# [CheckController.cs](https://github.com/Pierouge/openchatroom-server/blob/main/OpenChatRoom/Controllers/CheckController.cs) (checks connection state)
## GET `check` (takes no parameter)
**RETURNS:** `OK (200)`                  
This endpoint is used to "ping" the server. It automatically replies with OK
## GET `check/{username}` (takes one parameter (in the URL): `string username`)
**RETURNS:** `OK (200), BAD_REQUEST (400), UNAUTHORIZED (401), NOT_FOUND (404)`                              
This endpoint is used to check if the user is connected. This means, either the user has an opened session, or has a valid refresh token. In the last case, the session and the refresh token will be refreshed.                                            
The endpoint replies with `OK` if the user is indeed in a correct session (refreshed or not), or with `UNAUTHORIZED` if not. It replies with `NOT_FOUND` if the user was not found.

# [CrossForgeryController.cs](https://github.com/Pierouge/openchatroom-server/blob/main/OpenChatRoom/Controllers/CrossForgeryController.cs) (Gives the user a CSRF token)
## GET `csrf/token` (takes no parameter)                 
**RETURNS:** `OK (200) WITH string csrfToken`                               
The endpoint is used to receive a CSRF token.                              
It replies with `OK` and the token as a plain text body.

# [UserController.cs](https://github.com/Pierouge/openchatroom-server/blob/main/OpenChatRoom/Controllers/UserController.cs) (Controls the different user states)
**NOTE:** The authentication of this app is managed by an external SRP library, read through their [README.md](https://github.com/secure-remote-password/srp.net/blob/master/README.md#signing-up) for additional information on the protocol.
## POST `user/create` (takes one parameter (in the body): JsonArray as such: `[string userString, string saveLogin]`)
**RETURNS:** `CREATED (201), BAD_REQUEST (400), CONFLICT (409)`                             
This endpoint receives a jsonArray possessing all the data of the user (as a JSON serialized [User](https://github.com/Pierouge/openchatroom-server/wiki/Models#usercs)) and a bool (transferred as a string) determining if the user wants to save his session. In this case, the server generates a refresh token for the user and gives a new cookie containing the token to the user.                                              
The endpoint replies with `CREATED` if the user was successfully created, and with `CONFLICT` if the user already exists.
## GET `user/getSRPInfo/{username}/{clientEphemeralPublic}` (takes two parameters (in the URL): `string username, string clientEphemeralPublic`)
**RETURNS:** `OK (200) with Json serialized Directory as such: {{"salt", string salt}, {"server_public_ephemeral", string serverPublicEphemeral}}, NOT_FOUND (404)`                                                     
This endpoint manages the second phase of the SRP handshake (first server-side phase). It generates the server ephemeral from data inside the database, and answers with the public ephemeral and the stored salt.                                          
It replies with `OK` and the data if the user was found, and with `NOT_FOUND` if the user was not found.
## POST `user/srp-m2` (takes one parameter (in the body): a JsonObject as such: `{{"proof", string clientSessionProof}, {"saveLogin", string saveLogin}}`)
**RETURNS:** `OK (200) with the serverSessionProof as a plain text body, BAD_REQUEST (400), UNAUTHORIZED (401)`                           
This endpoint manages the fourth phase of the SRP handshake (second server-side phase). It generates the Proof of the server-side session with the client-side session proof and the already saved data. The string saveLogin, a serialized bool, informs the server if the user wants to save his session or not. If so, the server will generate the refresh token and add its cookie to the client.                                      
The endpoint replies with `OK` if the server-side authentication was a success, with `BAD_REQUEST` if the data was not formatted correctly, and with `UNAUTHORIZED` if the server-side authentication was a failure.
## GET `user/terminateSession` (takes no parameter)
**RETURNS:** `OK (200)`                                      
This endpoint deletes the complete session from the server, including the refresh token.                
It automatically returns `OK` when the operation is complete