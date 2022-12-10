
## What is JWT?

- Auth method for secure communication between client and server
- **structure: header.payload.signature(encoded Base64)**

1. Header: algorithm and token type

   ```json
   {
       "alg": "HS256",
       "typ": "JWT"
   }
   ```

2. Payload: data and addition information like claims
   - claims: 3 types of claims
     - Registered claims: predefined claims (recommended)
       - EXAMPLE: iss: issuer, sub: subject(id),  exp: expiration time,  
     - Public claims: custom claims
     - Private claims: custom claims

         ```json
         {
             "sub": "1234567890",
             "name": "John Doe",
             "admin": true
         }
         ```

3. Signature: encoded header and payload with secret key
   - save somewhere on the server that client can access

      ```js
       HMACSHA256(
          base64UrlEncode(header) + "." +
          base64UrlEncode(payload),
          secret
       )
      ```

## How to use JWT?

- At the end you get a JWT string that is completely unique to the client
- The request sent the JWT in the authorization header
- Uses the BEAR authentication scheme (Bearer <token>)
- The JWT is safe as long as the client dosnt find out the secret key
- <http://jwt.io/> is a good tool to decode JWTs
- The reason it is so popular is that the server can identify very quickly if data has been altered
-

## When to use JWT?

- user experience between 2 apps so the user dose not need to sign in again
