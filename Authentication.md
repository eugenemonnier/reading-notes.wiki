## User Modeling
- User information (e-mail, user name, address, etc)
  - Can be stored in plain text as long as DB is password protected &/or behind a firewall
- Passwords
  - Need to be encrypted before storing
- User models with sensitive data
  - Should never be sent to client applications
  - If application requires users to be able to read each others personal info
    - Create a secondary profile model and strictly limit access to it
## Hash Algorithms
- Takes a piece of data that and produces a hash that is difficult to reverse
- If the same piece of data is passed through the algo, the same hash will be created
- Useful for checking the integrity of data
- Passwords can be stored this way
  - A password cannot be retrieved from the hash
  - An entered password can be checked against the hashed password to see if they match
## Cypher Algorithms
- Takes a piece of data and a key and creates encrypted data
  - Data can be decrypted with key
- Useful for creating user tokens
## Basic Authorization
- Username and password are joined together with a `:`
- Then the string is base64 encoded
- The resulting string is set to the value of an Authorization header
- A server can decode the Basic Auth header to retrieve the data
- Typically the server will respond with a token so the user does not need to re-authenticate