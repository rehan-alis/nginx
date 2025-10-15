# Oracle Analytics SSO Integration Framework

## 1. Introduction
This document summarises the reference implementation that integrates Oracle Analytics Server (OAS) with a custom ASP.NET MVC single sign-on (SSO) service and downstream demo applications. The intent is to provide a repeatable pattern for technical teams that need to front OAS with a bespoke identity provider while maintaining secure header-based authentication.

## 2. High-Level Architecture
The environment contains four major components:

1. **Oracle Analytics Server (OAS)** – hosted at `http://10.41.255.143:9502`, exposes Oracle DV endpoints.
2. **Custom ASP.NET MVC SSO** – hosted at `http://10.41.255.148:8111`, authenticates users and issues the `oassso` cookie with the user identifier.
3. **Line-of-business applications** – e.g. demo app at `http://10.41.255.148:8080`, consumes the same SSO cookies and interacts with OAS content.
4. **NGINX reverse proxy** – hosted at `10.41.255.151`, terminates public traffic, injects identity headers for OAS, enforces CORS, and proxies traffic to the upstream services.

```
Client Browser → NGINX (10.41.255.151)
  ├─ /sso → ASP.NET SSO (10.41.255.148:8111)
  ├─ /dv/* → Oracle Analytics (10.41.255.143:9502)
  └─ demo hostnames → Demo applications (10.41.255.148:8080)
```

## 3. Authentication Flow
1. The user visits the SSO endpoint exposed by NGINX (e.g. `/sso/Account/Login`).
2. NGINX proxies the request to the ASP.NET MVC SSO (`proxy_pass http://10.41.255.148:8111/`) and rewrites asset paths so that resources load from `/auth/*` when rendered through the proxy.【F:oas.conf†L49-L79】
3. After successful authentication the SSO application issues an `oassso` cookie scoped to the shared domain.
4. When the user accesses OAS (`/dv/...` paths), NGINX reads the `oassso` cookie and injects it into the `OAM_REMOTE_USER` header that OAS expects for external authentication.【F:oas.conf†L107-L139】
5. OAS trusts the header and grants access to analytics content without presenting an Oracle login screen.

## 4. NGINX Configuration Breakdown

### 4.1 SSO Proxy Block (`/sso/`)
- Ensures upstream responses are not compressed (`proxy_set_header Accept-Encoding ""`) so that `sub_filter` can rewrite asset paths rendered by ASP.NET bundles.【F:oas.conf†L65-L79】
- Adds `sub_filter` rules so that `/Content`, `/bundles`, and `/Scripts` references continue to resolve when the SSO application is mounted under `/sso/` on the proxy.【F:oas.conf†L73-L78】
- Sets the `X-Subfilter` header for troubleshooting.

### 4.2 OAS Main Proxy (`location /`)
- Forwards all other requests to the OAS host, preserving client IP and protocol headers.【F:oas.conf†L107-L130】
- Injects the authenticated user via `proxy_set_header OAM_REMOTE_USER $cookie_oassso;`, binding Oracle authentication to the SSO-issued cookie.【F:oas.conf†L123-L124】
- Normalises CORS by stripping upstream headers then adding controlled values so browser-based clients like the demo application can call OAS APIs.【F:oas.conf†L126-L137】
- Handles `OPTIONS` pre-flight requests with a 204 response while keeping credentials allowed.【F:oas.conf†L137-L142】

### 4.3 Item Content Endpoint
- Adds cookie rewriting for `/dv/ui/api/v2/items-content/` responses to keep session cookies bound to the proxy hostname (`proxy_cookie_domain` and `proxy_cookie_path`).【F:oas.conf†L147-L158】
- Applies the same CORS policy as the main proxy block.

### 4.4 Logout Flow
- `/dv/ui/api/v1/appservices/logout` is proxied to the SSO sign-out endpoint to ensure user sessions terminate across both systems.【F:oas.conf†L86-L101】
- `/dv/ui/api/v1/appservices/logout_real` bypasses to the native OAS logout when required.【F:oas.conf†L103-L115】

### 4.5 Auxiliary Hosts
- `demo1.conf` exposes the demo application via NGINX, simply forwarding to the backend host.【F:demo1.conf†L1-L20】
- `sso.conf` exposes the SSO application for direct access if needed.【F:sso.conf†L1-L17】
- `bih.conf` shows an example static site served directly from NGINX (`/var/www/html`).【F:bih.conf†L1-L13】

## 5. Deployment Steps
1. **Provision Infrastructure** – Ensure the four hosts are reachable and that DNS or host entries map to their respective server names (e.g. `analytics.psw.gov.pk`, `demo1.psw.gov.pk`, `sso.psw.gov.pk`).
2. **Install NGINX** on `10.41.255.151` and place the configuration files from this repository into `/etc/nginx/conf.d/` or the appropriate include directory.
3. **Configure Certificates** – Replace the `listen 80` directives with TLS-enabled `listen 443 ssl` and reference your certificate files before production deployment.
4. **Deploy SSO Application** – Host the ASP.NET MVC application under IIS or Kestrel at `10.41.255.148:8111`. Ensure it issues the `oassso` cookie and supports proxy headers.
5. **Deploy Demo Apps** – Host business applications (e.g. `demo1`) on ports such as `8080`, ensuring they consume SSO cookies for authentication.
6. **Configure OAS** – Enable header-based authentication in Oracle Analytics so it reads the `OAM_REMOTE_USER` header and maps it to Oracle users/groups.
7. **Reload NGINX** – Run `nginx -t && systemctl reload nginx` to apply changes. Confirm the `X-Subfilter` and `OAM_REMOTE_USER` headers during testing.

## 6. Security Considerations
- Restrict cookie scope and set the `Secure` and `HttpOnly` flags in the SSO application to protect the `oassso` cookie.
- Limit exposure of the `/sso/` path to trusted networks or protect it with Web Application Firewall rules.
- Review and adjust CORS origins to match the set of approved client applications. Avoid wildcard `*` origins when credentials are allowed.
- Monitor proxy logs for authentication failures and unusual header values.
- Ensure TLS termination is enforced on all public endpoints.

## 7. Operational Guidance
- Use the `X-Subfilter` and `X-Debug-Location` headers when troubleshooting asset rewriting and routing issues.【F:oas.conf†L70-L111】
- Leverage `proxy_buffering` and timeout settings to accommodate heavy OAS workloads and long-running analytics queries.【F:oas.conf†L19-L37】
- Consider adding rate limiting or authentication at the proxy layer to prevent misuse.

## 8. Extensibility
- Additional applications can reuse the pattern by issuing compatible cookies and configuring new `server` blocks that point to their respective backends.
- To support federated identity, adapt the ASP.NET MVC SSO to authenticate against OAuth2, SAML, or enterprise identity providers, while keeping the cookie contract with NGINX unchanged.
- If WebSocket communication is required (e.g. for live analytics updates), uncomment and adjust the WebSocket location block in `oas.conf`.【F:oas.conf†L159-L165】

## 9. Conclusion
This framework demonstrates how to place a lightweight reverse proxy between Oracle Analytics Server and a bespoke SSO solution, enabling header-based authentication, controlled CORS, and a consistent user experience across analytics and companion applications. Teams can adopt this reference by reusing the NGINX patterns, aligning cookie semantics, and configuring OAS to trust the injected headers.
