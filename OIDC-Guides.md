# OIDC Guides
In the guides below, there may be omitted options when those options are set to the default value.

> [!TIP]
> Placeholders are used for common settings, like **your-client-id** and **your-client-secret**. OIDC (Endpoint) Info can be found in the dropdown tab on the admin OIDC and OIDC Client Create pages.

> [!CAUTION]
> Client IDs **must** be unique between clients. Client Secrets **must** be long and randomly generated. VoidAuth provides a generation option in the Client Secret field and an option to copy it to the clipboard for use in the OIDC Client application. Client Secrets are encrypted on disk.

## Immich
In Immich:
**Administration** > **Settings** > **OAuth Settings**
```
Issuer URL: Copy from OIDC Info in VoidAuth (Well-Known Endpoint)
Client ID: your-client-id
Client Secret: your-client-secret
Scope: openid profile email
```

In VoidAuth:
```
Client ID: your-client-id
Client Secret: your-client-secret
Redirect URLs:
  - https://immich.example.com/auth/login
  - https://immich.example.com/user-settings
  - app.immich:///oauth-callback
Application Type: native
Token Endpoint Auth Method: client_secret_post
```
> [!NOTE]
> Because Immich requires a custom scheme for it's mobile app (app.immich:///) you must set the **Application Type** in VoidAuth to 'native'. This has the side-effect that immich must be on a secure https:// url, since insecure http:// is not supported by the 'native' Application Type.

## Portainer
In Portainer:
**Settings** > **Authenticate**
1. Select **OAuth** from the Authentication Methods
2. Select **Custom** OAuth Provider
Fill the OAuth Configuration form as follows:
```
Client ID: your-client-id
Client secret: your-client-secret
Authorization URL: Copy from OIDC Info in VoidAuth (Authorization Endpoint)
Access token URL: Copy from OIDC Info in VoidAuth (Token Endpoint)
Resource URL: Copy from OIDC Info in VoidAuth (UserInfo Endpoint)
Redirect URL: your-portainer-url
User identifier: preferred_username
Scopes: openid profile groups email
Auth Style: In Params
```
> [!Note]
> Scopes are seperated by spaces, **not** by commas

In VoidAuth: Create OIDC Client
```
Client ID: your-client-id
Client Secret: your-client-secret
Redirect URLs: your-portainer-url
Token Endpoint Auth Method: client_secret_post
```
Screenshot(s):
<img width="1400" src="https://github.com/user-attachments/assets/f7cf9712-4259-43ce-bde1-fbe22a447763" />