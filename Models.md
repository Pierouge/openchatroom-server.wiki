The following page shows the different data models, mostly for the DB tables, the following screenshot shows the DB EER (soon to be added)
# [User.cs](https://github.com/Pierouge/openchatroom-server/tree/main/OpenChatRoom/Models/User.cs)
This is for the User table, it possesses key data to identify the user.   
                                         
**PROPERTIES:** `Primary Key VARCHAR(32) id, VARCHAR(32) username, VARCHAR(64) visibleName, VARCHAR(512) verifier, VARCHAR(512) salt, TINYINT(1) isAdmin`.
The id field is an automatically generated GUID.    
                           
**NOTE:** the types differ in C# from the SQL types defined here (VARCHAR(n) -> string with max size of n, TINYINT(1) -> bool). The source file also possesses variables for relationship entities.

# [RefreshToken.cs](https://github.com/Pierouge/openchatroom-server/blob/main/OpenChatRoom/Models/RefreshToken.cs)
This is for the refresh token table, it manages the current operating refresh tokens

**PROPERTIES:** `Primary Key VARCHAR(178) token, Primary Key VARCHAR(32) user, DATETIME expiryTime`. The token field is a randomly generated string of 178 characters and the expiryTime is DateTime + amount of days set in the parameters (default = 15)

**NOTE:** the types differ in C# from the SQL types defined here (VARCHAR(n) -> string with max size of n, DATETIME -> DateTime). The source file also possesses variables for relationship entities.
