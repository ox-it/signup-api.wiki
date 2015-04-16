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

### Person API

The person API will allow look-up by CUD ID:

* `/person/{cudId}`

Each person will be described by a HAL-JSON document with minimally the following attributes:

* `title` (display name)
* `email` (email address)

(Is that all we need at this stage?)

### Sign-up API

* `/group` — List groups an account has some sort of access to. `POST` creates a new group. Can either be an empty POST, or a JSON document supplying the initial group attributes. Groups JSON format specified using JSON Schema.
* `/group/{uuid}` — View a group. PUT updates all attributes; PATCH uses JSON PATCH to update attributes. Links to member/expected/unaccounted-for person collections
* `/group/{uuid}/members` — Collection of people in the group. POST with special JSON (defined by JSON Schema) to add/remove people to/from the group. DELETE empties collection. No PUT/PATCH support
* `/group/{uuid}/expected` — Collection of people expected to turn up. Can be updated similarly to the members collection
* `/group/{uuid}/unaccounted-for` — Collection of `expected ∖ members`. Could allow modification (e.g. add people here to remove them from members), but probably overkill.

