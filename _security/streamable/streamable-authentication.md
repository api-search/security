---
anonymous_access: false
api_key_in: []
api_specs:
- filename: streamable-ingests-api-openapi.yml
  format: yaml
  label: Streamable Ingests API
  slug: streamable-ingests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamable/openapi/streamable-ingests-api-openapi.yml
- filename: streamable-servers-api-openapi.yml
  format: yaml
  label: Streamable Servers API
  slug: streamable-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamable/openapi/streamable-servers-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Streamable Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Streamable secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Streamable
provider_slug: streamable
scheme_count: 1
schemes:
- description: Opaque access token issued by Streamable OAuth.
  flows:
  - authorizationUrl: https://auth.streamable.run/oauth2/auth
    flow: authorizationCode
    scopes: 3
    tokenUrl: https://auth.streamable.run/oauth2/token
  name: oauthAccessToken
  sources:
  - openapi/streamable-openapi.yml
  type: oauth2
slug: streamable-authentication
source_filename: streamable-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://api.streamable.run/docs\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauthAccessToken\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.streamable.run/oauth2/auth\n    tokenUrl: https://auth.streamable.run/oauth2/token\n    scopes: 3\n  description: Opaque access token issued by Streamable OAuth.\n  sources:\n  - openapi/streamable-openapi.yml\ndocs: https://api.streamable.run/docs\nderived_from: openapi/streamable-openapi.yml\ndetails:\n  flow: OAuth 2.1 Authorization Code with S256 PKCE\n  authorization_endpoint: https://auth.streamable.run/oauth2/auth\n  token_endpoint: https://auth.streamable.run/oauth2/token\n  revocation_endpoint: https://auth.streamable.run/oauth2/revoke\n  audience: https://api.streamable.run/v1\n  client_authentication: HTTP Basic\n  pkce_method: S256\n  token_type: 'Opaque bearer access token (Authorization:\
  \ Bearer <access_token>); \"Do not inspect the token format.\"'\n  refresh: Each authorization-code exchange returns an access token and a rotating refresh token; replace both stored tokens\n    after each refresh and do not reuse the old refresh token.\n  revocation_propagation: Access-token revocation can take up to 30 seconds to reach the API.\n  app_registration: Developer applications at https://streamable.run/developers/apps (login required); Streamable must approve\n    the application before use.\n  requirement: The user must have an active Streamable subscription (ingest reads); start requires active subscription or\n    pass access.\n  discovery: https://auth.streamable.run/.well-known/openid-configuration\nwebhook_auth:\n  agency_notifications: X-Streamable-Signature header t=<Unix seconds>,v1=<hex digest>; HMAC-SHA256 over timestamp + \".\" +\n    raw body with the per-endpoint secret; reject timestamps more than five minutes off.\n  signup_webhook: Configured secret travels\
  \ in X-Streamable-Secret.\n"
source_yaml_url: https://artifacts.apis.io/streamable/authentication/streamable-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Live Streaming
- Video
- OBS
- Cloud Hosting
- Creator Economy
- OAuth
- Webhook
---
