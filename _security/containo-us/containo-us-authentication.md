---
anonymous_access: false
api_key_in: []
api_specs:
- filename: containo-us-openapi-generated.yml
  format: yaml
  label: containo API
  slug: containo-us-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/containo-us/openapi/_ae-authored/containo-us-openapi-generated.yml
auth_types: []
description: Authentication schemes for Traefik Enterprise OAuth middlewares
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: containo Authentication
name_suffix: Authentication
oauth_flows: []
overview: containo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: containo
provider_slug: containo-us
scheme_count: 3
schemes:
- evidence: The OAuth 2.0 Client Credentials middleware allows Traefik Enterprise to secure routes using the OAuth 2.0 Client Credentials flow as described in the RFC 6749 .
  flows:
  - client_credentials
  how_to_obtain: Provide clientID and clientSecret in the Authentication Source configuration.
  name: OAuth 2.0 Client Credentials
  token_url: https://tenant.auth0.com/oauth/token
  type: oauth2
- evidence: 'headerAuthScheme: Bearer'
  how_to_obtain: Client sends the access token in the Authorization header using the Bearer scheme.
  name: OAuth 2.0 Token Introspection (client token)
  type: http-bearer
- evidence: 'authorizationHeader: Basic dGVzdDp0ZXN0'
  how_to_obtain: Provide a Basic Authorization header (e.g., "Basic dGVzdDp0ZXN0") when calling the introspection endpoint.
  name: OAuth 2.0 Token Introspection (introspection server auth)
  token_url: https://localhost/oauth2/introspect
  type: http-basic
slug: containo-us-authentication
source_filename: containo-us-authentication.yml
source_heading: Authentication Profile
source_url: https://doc.traefik.io/traefik-enterprise/middlewares/oauth-client-creds/
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://doc.traefik.io/traefik-enterprise/middlewares/oauth-client-creds/\nsources:\n- https://doc.traefik.io/traefik-enterprise/middlewares/oauth-client-creds/\n- https://doc.traefik.io/traefik-enterprise/middlewares/oauth-intro/\n- https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/oauth2-client-credentials/\n- https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/oauth2-token-introspection/\ndescription: Authentication schemes for Traefik Enterprise OAuth middlewares\nschemes:\n- type: oauth2\n  name: OAuth 2.0 Client Credentials\n  evidence: The OAuth 2.0 Client Credentials middleware allows Traefik Enterprise to secure routes using the OAuth 2.0 Client Credentials flow\n    as described in the RFC 6749 .\n  flows:\n  - client_credentials\n  token_url: https://tenant.auth0.com/oauth/token\n  how_to_obtain: Provide clientID\
  \ and clientSecret in the Authentication Source configuration.\n- type: http-bearer\n  name: OAuth 2.0 Token Introspection (client token)\n  evidence: 'headerAuthScheme: Bearer'\n  how_to_obtain: Client sends the access token in the Authorization header using the Bearer scheme.\n- type: http-basic\n  name: OAuth 2.0 Token Introspection (introspection server auth)\n  evidence: 'authorizationHeader: Basic dGVzdDp0ZXN0'\n  token_url: https://localhost/oauth2/introspect\n  how_to_obtain: Provide a Basic Authorization header (e.g., \"Basic dGVzdDp0ZXN0\") when calling the introspection endpoint.\ndocs: https://doc.traefik.io/traefik-enterprise/middlewares/oauth-client-creds/\n"
source_yaml_url: https://artifacts.apis.io/containo-us/authentication/containo-us-authentication.yml
summary_line: 3 schemes
tags:
- API Gateway
- API Management
- Kubernetes Ingress
- AI Gateway
- MCP Gateway
- Cloud‑Native Proxy
---
