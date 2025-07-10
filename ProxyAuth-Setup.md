## Setup
You can set up ProxyAuth secured domains on the VoidAuth Admin ProxyAuth Domains page.

<p align=center>
<img align=center src="https://github.com/user-attachments/assets/b774693a-6ef2-4d15-b193-dbc1a8388f3a" width="300" />
</p>

> [!CAUTION]
> If no group is assigned to a ProxyAuth Domain, then **any signed in user** will have access to that domain.

When a user navigates to a protected domain, their access will be checked against all ProxyAuth Domains from **most specific** to **least specific**. In the example below, a user with only the group **users** would **not** have access to **app.example.com/admin/user_accounts** but would have access to **app.example.com/home**. They would likewise not have access to **secret.example.com**.

<p align=center>
<img align=center src="https://github.com/user-attachments/assets/3f0b0afc-5bcf-436c-8def-f45e68adb019" width="800" />
</p>

When creating ProxyAuth Domains, remember that the trailing "**/**" and separators like "**.**" **ARE CHECKED**. Access to ***.example.com** would not give access to **example.com**, they must be added seperately.

> [!IMPORTANT]
> You can set up a wildcard ProxyAuth Domain **\*/\*** which will cover any domain not specifically listed in your ProxyAuth Domain settings. Special care should be taken to make sure such a domain has a restrictive group assigned like **owners** or **admins**.

During navigation to a protected domain, if the user is not signed in they are redirected to the login page. If they are signed in but their user is not in a group in the ProxyAuth Domain, they will be Forbidden from continuing. 

As an alternative to a signed in user, the ProxyAuth endpoints also support authentication/authorization through the Authorization header using Basic Auth. This lets you set up "application" users for monitoring and API access to protected domains.

VoidAuth exposes two proxy auth endpoints, which one you use will depend on your reverse-proxy.

| Endpoint                | Reverse Proxy |
| ------------------------| ------------- |
| /api/authz/forward-auth | [Caddy](https://caddyserver.com/docs/caddyfile/directives/forward_auth), [Traefik](https://doc.traefik.io/traefik/middlewares/http/forwardauth/)  |
| /api/authz/auth-request | [NGINX](https://nginx.org/en/docs/http/ngx_http_auth_request_module.html) |

> [!WARNING]
> You must set up your reverse-proxy **AND** VoidAuth correctly to protect a domain! This will usually involve modifying your reverse-proxy config to put the domain 'behind' VoidAuth, and then adding that domain to the VoidAuth ProxyAuth Domain list with an access group(s).

## Caddy
You can setup ProxyAuth using [Caddy](https://caddyserver.com) as a reverse-proxy with the following CaddyFile which protects domain **app.example.com** using VoidAuth hosted on **auth.example.com**
``` Caddyfile
# Serve the authentication gateway itself
auth.example.com {
  reverse_proxy voidauth:3000
}

# Serve your app
app.example.com {
  forward_auth voidauth:3000 {
    uri /api/authz/forward-auth
    copy_headers Remote-User Remote-Groups Remote-Name Remote-Email
  }

  reverse_proxy app:8080
}
```