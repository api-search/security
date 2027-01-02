---
anonymous_access: false
api_key_in: []
api_specs:
- filename: runlocal-ai-customer-api-openapi.yml
  format: yaml
  label: RunLocal Customer API
  slug: runlocal-ai-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runlocal-ai/openapi/runlocal-ai-customer-api-openapi.yml
- filename: runlocal-ai-tooling-api-openapi.yml
  format: yaml
  label: RunLocal Tooling API
  slug: runlocal-ai-tooling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runlocal-ai/openapi/runlocal-ai-tooling-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: RunLocal Authentication
name_suffix: Authentication
oauth_flows: []
overview: RunLocal secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: RunLocal
provider_slug: runlocal-ai
scheme_count: 2
schemes:
- description: A workspace API key (rlk_..., valid for 90 days) or a WorkOS session access token from the browser or device flow. A session token is short-lived and identifies the person rather than an integration. Only a session token can create an API key.
  key_lifetime: 90 days
  key_prefix: rlk_
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/runlocal-ai-openapi.yml
  type: http
- device_authorization_endpoint: https://auth.runlocal.ai/oauth2/device_authorization
  dynamic_client_registration: https://auth.runlocal.ai/oauth2/register
  flow: urn:ietf:params:oauth:grant-type:device_code
  issuer: https://auth.runlocal.ai
  name: device-sign-in
  note: Use the OAuth 2.0 device authorization grant (RFC 8628) with the values of client-config. The refresh token rotates. The resulting session access token is the bearer token; only a session token can create an API key (POST /api/v1/auth/api-keys). The same authorization server protects the MCP endpoint (oauth-protected-resource).
  pkce:
  - S256
  scopes_supported:
  - email
  - offline_access
  - openid
  - profile
  sources:
  - https://warmhearted-akita-551.eu-west-1.convex.site/api/v1/sign-in-guide
  - https://www.runlocal.ai/.well-known/oauth-authorization-server
  standard: RFC 8628
  token_endpoint: https://auth.runlocal.ai/oauth2/token
  type: oauth2
slug: runlocal-ai-authentication
source_filename: runlocal-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- openapi/runlocal-ai-openapi.yml\n- https://warmhearted-akita-551.eu-west-1.convex.site/api/v1/sign-in-guide\n- https://www.runlocal.ai/.well-known/oauth-authorization-server\n- https://www.runlocal.ai/skill.md\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A workspace API key (rlk_..., valid for 90 days) or a WorkOS session access token from the browser or device flow. A session token is short-lived and identifies the person rather than an\n    integration. Only a session token can create an API key.\n  sources:\n  - openapi/runlocal-ai-openapi.yml\n  key_prefix: rlk_\n  key_lifetime: 90 days\n- name: device-sign-in\n  type: oauth2\n  flow: urn:ietf:params:oauth:grant-type:device_code\n  standard: RFC 8628\n  issuer: https://auth.runlocal.ai\n  device_authorization_endpoint: https://auth.runlocal.ai/oauth2/device_authorization\n  token_endpoint: https://auth.runlocal.ai/oauth2/token\n\
  \  scopes_supported:\n  - email\n  - offline_access\n  - openid\n  - profile\n  pkce:\n  - S256\n  dynamic_client_registration: https://auth.runlocal.ai/oauth2/register\n  note: Use the OAuth 2.0 device authorization grant (RFC 8628) with the values of client-config. The refresh token rotates. The resulting session access token is the bearer token; only a session token\n    can create an API key (POST /api/v1/auth/api-keys). The same authorization server protects the MCP endpoint (oauth-protected-resource).\n  sources:\n  - https://warmhearted-akita-551.eu-west-1.convex.site/api/v1/sign-in-guide\n  - https://www.runlocal.ai/.well-known/oauth-authorization-server\ndocs: https://warmhearted-akita-551.eu-west-1.convex.site/api/v1/sign-in-guide\naccess:\n  invite_only: true\n  note: 'An account with no invite gets 403 AUTH.NOT_INVITED: stop, and tell the user to ask Runlocal for access.'\n"
source_yaml_url: https://artifacts.apis.io/runlocal-ai/authentication/runlocal-ai-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Edge AI
- Physical AI
- Model Optimization
- Machine Learning
- AI Agents
- MCP
- Developer Tools
---
