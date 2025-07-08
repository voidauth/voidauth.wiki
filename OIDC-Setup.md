### OIDC

When setting up OIDC Clients (Apps) you should follow the guide provided by the application. You will be able to set all the configuration values using the VoidAuth OIDC Clients admin page by creating a new OIDC Client. An example App OIDC documentation guide:

```
client_id: "your-client-id"
client_secret: "a secure secret"
redirect_url: "https://client-domain.com/oidc/callback"
token_endpoint_auth_method: "client_secret_post"
response_types: "code"
grant_types: "authorization_code"
```

<p align="center">
  <img src="https://raw.githubusercontent.com/voidauth/voidauth/refs/heads/main/docs/oidc_client.png" width="200">
</p>

The OIDC Client page starts with sensible defaults, but you must follow the application OIDC setup guide parameters exactly or it is likely your OIDC integration will not work.