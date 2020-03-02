## Bearer Authentication
- Following a successful authorization, a secondary authentication method called a "Bearer Token" can be used
- Bearer Tokens: encoded JSON objects that contain information to prove that a client has previously authenticated itself
- Clients make subsequent requests to the server with the Bearer Token in the header
  - `Authorization: Bearer enconded.jsonwebtoken.here`
## JSON Web Tokens
- JWT is an open standard for securely transmitting data between server-client-etc.
- Verifies the integrity of the claims contained within.
- Encrypted tokens hide those claims from external parties.
- Tokens signed using a combination of public & private key pairs certifies that the only party holding the private key is the one that signed it
- Primary uses
  - Authorization: Single sign on. 
  - Information exchange: Securely transmit data.