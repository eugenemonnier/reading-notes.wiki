## OAUTH2.0
* Gives another site access to your information on another site as a way to authenticate your identity.
* The other site is given a token and essentially becomes an instance of the user
* Should only use with trusted sites as the site given OAUTH access can read, manipulate, and delete all of the user's information from the site providing OAUTH access.

## How does it work?
* Application requests OAUTH access with specific permissions
* User agrees
* The remote service sends the application a one-time-use `Code`
* Application calls back to the remote service using a special address to exchange the `Code` for an access `Token`
* Once access has been granted to the application, it will be able to continue contacting the remote service, utilizing that access `Token` to collect information on behalf of the user.

## Access Code
* Primary variables used for the initial request
  * `response_type=code` indicates that the server is looking to be granted an authorization code
  * `client_id=<your client id>` informs the authorization server which specific app the user is granting access to
  * `redirect_uri=<your redirect uri>` informs the authorization server