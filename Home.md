Welcome to the signup-api wiki!

## API layout

### Authentication API

* `/token` — OAuth2 token endpoint
* `/authorize` — OAuth2 authorize endpoint
* `/webauth` — Webauth protected. Uses `next` query param to go back to where we came from
* `/account` — account list (paginated). allow search
* /account/{principalName} (e.g. `/account/abcd0123@OX.AC.UK`, '/account/api-client%2Fwww.aardvark.ox.ac.uk@OX.AC.UK`)

The token endpoint should support Negotiate auth. It should also be possible to provide a standard client secret, which is checked against the University's Kerberos infrastructure. Each client should have the following attributes:

* whether they can provide a standard client secret (i.e. can not use Negotiate)
* which grants they may perform
* OAuth2 redirect URIs
* available OAuth2 scopes
* whether they can auto-authorize (I think. Will need to consider security implications)

The authorize endpoint should be Webauth-protected, redirecting through `/webauth` to perform the login.

This part of the API shouldn't be maintained as part of this project, but should be reusable across API projects.

###  Sign-up API

…