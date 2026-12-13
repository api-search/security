---
anonymous_access: false
api_key_in: []
api_specs:
- filename: area2-openapi-generated.yml
  format: yaml
  label: Area2 Perception Gateway API
  slug: area2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area2/openapi/_ae-authored/area2-openapi-generated.yml
auth_types: []
description: Area2 uses HTTP Basic authentication to obtain a DevJWT token and then uses that token as a Bearer token in subsequent API calls.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Area2 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Area2 declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Area2
provider_slug: area2
scheme_count: 3
schemes:
- evidence: Obtain a DevJWT token for API access using HTTP Basic auth.
  header: Authorization
  how_to_obtain: Send a POST request to https://auth.area2-ai.com/token with an Authorization header containing "Basic " followed by base64(client_id:client_secret).
  location: header
  name: Basic
  note: 'Docs examples send grant_type=client_credentials form-encoded (API overview) or no body (Authentication page); the Open Presence API.md says "HTTP Basic application ID/secret, Content-Type: application/json, body {}". Response: {"access_token","token_type":"bearer","expires_in":3600}. "Long-lived tokens are available for allowlisted clients."'
  token_url: https://auth.area2-ai.com/token
  type: http-basic
- evidence: 'All API requests require a DevJWT token obtained from the Auth service:'
  header: Authorization
  how_to_obtain: Include the token in the Authorization header as "Bearer <access_token>" when calling any Area2 API endpoint.
  location: header
  name: Bearer
  type: http-bearer
- authorization_url: https://auth.area2-ai.com/authorize
  evidence: GET https://auth.area2-ai.com/.well-known/oauth-authorization-server returned 200 on 2026-12-09
  flows:
  - authorization_code
  - refresh_token
  issuer: https://auth.area2-ai.com
  name: A2 Auth authorization server (RFC 8414 metadata)
  note: Served metadata advertises a public-client authorization-code + PKCE flow that the developer docs do not describe; recorded as served, not as documented guidance.
  pkce:
  - S256
  scopes:
  - a2:capture
  - a2:actions:productivity
  - a2:actions:summary
  - a2:sessions:write
  token_endpoint_auth_methods:
  - none
  token_url: https://auth.area2-ai.com/token
  type: oauth2
slug: area2-authentication
source_filename: area2-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.area2.ai/docs/api/authentication
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.area2.ai/docs/api/authentication\nsources:\n- https://developer.area2.ai/docs/api/authentication\n- https://developer.area2.ai/docs/api/overview\n- https://developer.area2.ai/docs/quickstart\n- https://auth.area2-ai.com/.well-known/oauth-authorization-server\n- https://gitlab.com/area2-open/open-presence-developers/-/raw/main/docs/API.md\ndescription: Area2 uses HTTP Basic authentication to obtain a DevJWT token and then uses that token as a Bearer token in subsequent API calls.\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: Obtain a DevJWT token for API access using HTTP Basic auth.\n  location: header\n  header: Authorization\n  token_url: https://auth.area2-ai.com/token\n  how_to_obtain: Send a POST request to https://auth.area2-ai.com/token with an Authorization header containing \"Basic \" followed by base64(client_id:client_secret).\n  note: 'Docs\
  \ examples send grant_type=client_credentials form-encoded (API overview) or no body (Authentication page); the Open Presence API.md says \"HTTP Basic application ID/secret, Content-Type: application/json, body {}\". Response: {\"access_token\",\"token_type\":\"bearer\",\"expires_in\":3600}. \"Long-lived tokens are available for allowlisted clients.\"'\n- type: http-bearer\n  name: Bearer\n  evidence: 'All API requests require a DevJWT token obtained from the Auth service:'\n  location: header\n  header: Authorization\n  how_to_obtain: Include the token in the Authorization header as \"Bearer <access_token>\" when calling any Area2 API endpoint.\n- type: oauth2\n  name: A2 Auth authorization server (RFC 8414 metadata)\n  evidence: GET https://auth.area2-ai.com/.well-known/oauth-authorization-server returned 200 on 2026-12-09\n  issuer: https://auth.area2-ai.com\n  authorization_url: https://auth.area2-ai.com/authorize\n  token_url: https://auth.area2-ai.com/token\n  flows:\n  - authorization_code\n\
  \  - refresh_token\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - a2:capture\n  - a2:actions:productivity\n  - a2:actions:summary\n  - a2:sessions:write\n  note: Served metadata advertises a public-client authorization-code + PKCE flow that the developer docs do not describe; recorded as served, not as documented guidance.\nnote: 'Documented flow: client credentials over HTTP Basic at https://auth.area2-ai.com/token, returning a DevJWT (default 60 min) used as Bearer; scopes, allowed origins and act-as rights are embedded in token claims. The authorization server also publishes RFC 8414 metadata advertising authorization_code/refresh_token with PKCE S256.'\ndocs: https://developer.area2.ai/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/area2/authentication/area2-authentication.yml
summary_line: 3 schemes
tags:
- Presence
- Artificial Intelligence
- Interaction
- Privacy
- Developers
- Assistant
- Human-Computer Interaction
- Agents
- Typing Dynamics
- Context
---
