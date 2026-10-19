You can integrate Kitsu with Keycloak using either OpenID Connect (OIDC) or SAML 2.0, by configuring Kitsu’s OIDC or SAML settings and registering Kitsu as a client in Keycloak. Magic Lantern Workbench uses OIDC.

# OIDC Integration

Kitsu supports OpenID Connect SSO via its _/api/auth/oidc/callback_ endpoint.

## Enable OIDC in Kitsu

To enable OIDC with Keycloak, set the following in _/etc/zou/zou.env_:

`````
OIDC_ENABLED=true
OIDC_IDP_NAME=Keycloak
OIDC_DISCOVERY_URL=https://keycloak.example.com/realms/myrealm/.well-known/openid-configuration
OIDC_CLIENT_ID=<your_keycloak_client_id>
OIDC_CLIENT_SECRET=<your_keycloak_client_secret>
`````

* OIDC_DISCOVERY_URL must point to Keycloak’s OpenID configuration document.
* OIDC_CLIENT_ID and OIDC_CLIENT_SECRET are from the Keycloak client registration.
* Optional: set OIDC_SCOPES, OIDC_EMAIL_CLAIM, OIDC_GIVEN_NAME_CLAIM, OIDC_FAMILY_NAME_CLAIM, OIDC_REQUIRE_EMAIL_VERIFIED, and OIDC_SKIP_2FA as needed 

## Register Kitsu in Keycloak

Create an OIDC Client in Keycloak.

Set the Redirect URIs to include:

`````
https://<your_kitsu_domain>/api/auth/oidc/callback
`````

Configure client authentication (client ID/secret) and required scopes (e.g., openid, email, profile).

## Authentication Flow

* User clicks “Login with Keycloak” on Kitsu.
* Kitsu redirects to Keycloak’s login page.
* On return, Kitsu binds the account to the Keycloak identity (by iss and sub claims) and signs in or creates the account