nlf-auth is an OAuth2-compliant proxy/authorization server that transparently and statelessly chains the authentication to NIF’s Buypass OIDC. It maps the authenticated user to an NIF person_id (via NIF APIs), checks membership/activity eligibility (via Lungo the membership api), and issues its own JWTs if the user successfully authenticates via NIF and the local checks passes.

It is not a full standards-compliant OAuth2/OIDC provider but implements a subset of the standards.

## Getting started
You must obtain the production base URL, your registered client_id / client_secret, allowed redirect URI(s), expected scope, and response_type from NLF.

Your client must be pre-registered with at least:
- client_id
- client_secret
- redirect_uri (prefix match is used)
- scope (defaults to `read`
- response_type (use "code" for the authorization-code style flow)
- activities (optional list of allowed activities; if validated, the user must have at least one membership in one of the activities)
- organizations (optional list of allowed organizations; if validated, the user must have at least membership in one of the listed clubs or disciplines)
- certificate material for JWT signing/verification is not required

You might have success pointing your client to the well-known definition file at https://<NLF_AUTH_SERVER_BASE_URL>/.well-known

## Summary Authorization Code Flow
1. Redirect the user-agent to the nlf-auth authorization endpoint. 
2. nlf-auth validates the request, creates an internal signed state JWT, and redirects the user to NIF/Buypass OIDC.
3. After a successful Buypass login + person_id lookup + activity or organization check, nlf-auth redirects back to your redirect_uri with a JWT placed in the query parameter named by your registered response_type (i.e. code=… when response_type=code).
4. Your backend then POSTs that value as the code to the token endpoint and receives access-, refresh- and id tokens (JWTs). This includes nif's person_id (which is used in the membership api), the legacy Melwin membership id (if exists) and id token will also contain `roles` which are based on the users competences and functions.
5. If successful, your application now have an identified user (auth) and the `roles`which could be mapped to your local authz

## Detailed Authorization Code Flow
### 1. Start the authorization request

Redirect the browser with a GET to:
```http
GET https://<NLF_AUTH_SERVER_BASE_URL>/auth
  ?client_id=<your_client_id>
  &redirect_uri=<your_registered_redirect_uri+path>
  &response_type=code
  &scope=read
  &shebang=0          # optional; set to 1 for hash-bang-routing SPAs (adds #!/ )
```

- all of client_id, redirect_uri and response_type are required.
- scope must match the value registered for the client exactly, defaults to `read`.
- redirect_uri is checked with a prefix match against the registered value.
- the server itself generates and signs a state JWT that carries the original parameters; you do not need to supply a state (though adding your own is still good practice for CSRF protection on your side).

On *validation failure* the server either renders an error page or redirects back to your redirect_uri with error / error_description.

### 2. Handling the callback

After successful authentication the user is redirected to your redirect_uri with query parameters similar to:
```http
?code=<JWT>
&token_type=JWT
&expires_in=<seconds>
&scope=<scope>
&id_token=<nif id token>
```

Treat the value of code as a short-lived authorization code (it is a signed JWT issued by nlf-auth).
Verify that any state you sent matches (if you added one).
Never expose the client secret in the browser.

The `id_token` in the query parameters hitting your redirect_uri is the id_token issued by NIF. If your application want to be able to log the user out of the NIF SSO session, you need to store the token for use as `/logout?id_token_hint=<nif_id_token>&...` 

### 3. Exchange the code for tokens

From your backend, POST (form-urlencoded) to:
```http
POST https://<NLF_AUTH_SERVER_BASE_URL>/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=<the_code_from_callback>
&client_id=<your_client_id>
&client_secret=<your_client_secret>
&redirect_uri=<your_registered_redirect_uri+path>
```

A successful response (JSON) looks roughly like:

```json
{
  "access_token": "<JWT>",
  "token_type": "bearer",
  "expires_in": ...,
  "refresh_token": "<JWT>",
  "scope": "read",
  "person_id": 12345,
  "id_token": "<JWT>",
}
```
Treat the JWT expiry claim as authoritative.

On failure you receive a JSON error (access_denied, etc.) with a 401.

The `id_token` should contain:

```json
{
  "iss": <ISSUER>,
  "exp": <timestamp>,
  "iat": <timestamp>,
  "person_id": <int>,
  "melwin_id": <int>,
  "client_id": <client_id>,
  "full_name": first_name + ' ' + last_name,
  "first_name": first_name,
  "last_name": last_name,
  "email": email,
  "activities": [activities,...],
  "aud": <client_id>,
  "sub": <email>,
  "roles": ["klubb_klubbmedlem", "motorfly_instruktor", "nlf_pfly"]
}
```

`activities` are the NIF activity id representing the respective "seksjon":
```json
{
    'Luftsport/Fallskjerm': 109,
    'Luftsport/Modellfly': 236,
    'Luftsport/Motorfly': 238,
    'Luftsport/Hang-, para- og speedglider': 110,
    'Luftsport/Mikrofly': 237,
    'Luftsport/Seilfly': 111,
    'Luftsport/Ballongflyging': 235
}
```

The `roles` field contains a simplefied list of the users functions (roles) registered at the level your client is registered for:
- your client is registered and will verify membership in activity (seksjon), then all functions (roles) are retrieved as they are in respective activities. So it will become `motorfly_klubbleder` as in the user has the role leder in one of the activities' clubs.
- your client is registered and will verify on organizations (club or discipline), then all functions which are mapped to the club level be prefixed `klubb_*` and to the respective activities in the clubs, `<activity>_*` like `motorfly_instruktor`, `fallskjerm_instruktor`.

The `roles`field also holds the users competences in short form. To be able to map the competences to local authz, the developer should be familiar with the competences used in respective activities.

For more comprehensive user acl requirements, membership api access can resolve this.

### 4. Using the tokens

The access token is a JWT signed with your client’s private key (RS256).

Claims typically include iss, exp, iat, person_id, melwin_id, client_id.

Verify the signature with the corresponding public certificate that belongs to your client_id (only for `access_token` flow). The public certificate can be found via the /.well-known/jwks.json

### 5. Logout

Using the `/logout` endpoint proxies the user to the Buypass logout endpoint. Note that this will kill the NIF SSO session for all applications like MinIdrett, Klubbadmin, Sportsadmin etc. Using the logout resource is optional for whatever context exists in the local application.

To be able to log out of NIF successfully you need to have the nif id_token, `id_token` from 2., and add it as `id_token_hint` to the query params. 

```http
GET https://<NLF_AUTH_SERVER_BASE_URL>/logout
  ?client_id=<your_client_id>
  &redirect_uri=<your_registered_redirect_uri+path>
  &id_token_hint=<nif_id_token>
```

You should let your local application handle logout locally before redirecting to the external logout. 

## Useful endpoints (all require a valid client):
```
POST /verify – body {"access_token": "…", "client_id": "…"}
POST /introspection – form access_token/id_token, client_id, client_secret (verifies the token and returns it as valid json)
POST /revoke – body with access_token + client_id 
POST /user or /userinfo – retrieve basic user info / person_id (id_token)
```

## Important behavioural notes

Activity / membership verification: After Buypass login, which every NIF member can successfully log into, nlf-auth looks up the and checks that the person has at least one valid membership in one of the activities or organizations listed for your client. Failure → access_denied.

The internal upstream flow always uses the authorization-code grant against NIF/Buypass; the client never talks to Buypass directly.


## Minimal client example (Python / requests)

```python
import urllib.parse
import requests
from flask import Flask, redirect, request 

AUTH_BASE = "https://<NLF_AUTH_SERVER_BASE_URL>"
AUTH_PATH = "auth"         
TOKEN_URL = f"{AUTH_BASE}/token"
CLIENT_ID = "your_client_id"
CLIENT_SECRET = "your_client_secret"
REDIRECT_URI = "https://yourapp.example.com/callback"
SCOPE = "read" # default

app = Flask(__name__)

@app.route("/login")
def login():
"""Redirects the user to nlf-auth with correct query params"""
    params = {
        "client_id": CLIENT_ID,
        "redirect_uri": REDIRECT_URI,
        "response_type": "code",
        "scope": SCOPE,
    }
    url = f"{AUTH_BASE}/{AUTH_PATH}?{urllib.parse.urlencode(params)}"
    return redirect(url)

@app.route("/callback")
def callback():
"""Receives the callback from nlf-auth after the user has authenticated via Buypass. The token is then posted to /token"
    code = request.args.get("code") # The authorization code token `&code=<token>
    if not code:
        return "error: " + request.args.get("error", "unknown"), 400

    data = {
        "grant_type": "authorization_code",
        "code": code,
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET,
        "redirect_uri": REDIRECT_URI,
    }
    resp = requests.post(TOKEN_URL, data=data)
    if resp.status_code != 200:
        return resp.text, resp.status_code

    tokens = resp.json() 
    # Store tokens securely, verify JWT signature, extract person_id, etc.
    return f"Logged in as person_id={tokens.get('person_id')}"
```

## Getting started
Contact the Norges Luftsportforbund to register your client.

Make sure to confirm that your response_type is set to `code`.

Implement the redirect → callback → token-exchange sequence above.

Always validate the JWT signature and claims before trusting person_id or granting access in your application.


