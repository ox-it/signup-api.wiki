Welcome to the signup-api wiki!

## API layout

### Authentication API

* `/token` — OAuth2 token endpoint
* `/authorize`
* `/webauth` — Webauth protected. Uses `next` query param to go back to where we came from
* `/account` — account list (paginated). allow search
* /account/{principalName} (e.g. `/account/abcd0123@OX.AC.UK`, '/account/api-client%2Fwww.aardvark.ox.ac.uk@OX.AC.UK`)

The token endpoint supports Webauth for humans, and Kerberos (for a client credential grant) for robots that aren't acting on behalf of anyone else.

### 