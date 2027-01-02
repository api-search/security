---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rmfg-agent-auth-api-openapi.yml
  format: yaml
  label: RMFG Agent Auth API
  slug: rmfg-agent-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-agent-auth-api-openapi.yml
- filename: rmfg-agent-projects-api-openapi.yml
  format: yaml
  label: RMFG Agent projects API
  slug: rmfg-agent-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-agent-projects-api-openapi.yml
- filename: rmfg-checkout-api-openapi.yml
  format: yaml
  label: RMFG Checkout API
  slug: rmfg-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-checkout-api-openapi.yml
- filename: rmfg-design-uploads-api-openapi.yml
  format: yaml
  label: RMFG Design uploads API
  slug: rmfg-design-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-design-uploads-api-openapi.yml
- filename: rmfg-designs-api-openapi.yml
  format: yaml
  label: RMFG Designs API
  slug: rmfg-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-designs-api-openapi.yml
- filename: rmfg-feedback-api-openapi.yml
  format: yaml
  label: RMFG Feedback API
  slug: rmfg-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-feedback-api-openapi.yml
- filename: rmfg-images-api-openapi.yml
  format: yaml
  label: RMFG Images API
  slug: rmfg-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-images-api-openapi.yml
- filename: rmfg-manufacturing-v1-api-openapi.yml
  format: yaml
  label: RMFG Manufacturing V1 API
  slug: rmfg-manufacturing-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-manufacturing-v1-api-openapi.yml
- filename: rmfg-materials-api-openapi.yml
  format: yaml
  label: RMFG Materials API
  slug: rmfg-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-materials-api-openapi.yml
- filename: rmfg-quotes-api-openapi.yml
  format: yaml
  label: RMFG Quotes API
  slug: rmfg-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-quotes-api-openapi.yml
auth_types:
- http
- oauth2
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: RMFG Authentication
name_suffix: Authentication
oauth_flows: []
overview: RMFG secures its APIs with http, oauth2, and apiKey across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: RMFG
provider_slug: rmfg
scheme_count: 4
schemes:
- description: 'Preferred public API authentication: Authorization: Bearer <access token or API key>'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/rmfg-openapi.yml
  type: http
- authorizationUrl: https://api.rmfg.com/v1/oauth/authorize
  client_secret: none issued (token_endpoint_auth_method none; public client_id rmfg-agent for device flow)
  deviceAuthorizationUrl: https://api.rmfg.com/v1/oauth/device/code
  evidence: Clients with OAuth discover sign‑in automatically (protected‑resource metadata, dynamic client registration, and S256 PKCE).
  flows:
  - device_code
  - authorization_code (PKCE S256)
  - refresh_token
  issuer: https://api.rmfg.com
  metadata: https://api.rmfg.com/.well-known/oauth-authorization-server
  name: RMFG OAuth (account connection)
  protected_resource: https://api.rmfg.com/.well-known/oauth-protected-resource
  refresh_note: Save the replacement refresh token every time. Reusing a consumed refresh token revokes the whole connection.
  registrationUrl: https://api.rmfg.com/v1/oauth/register
  revocationUrl: https://api.rmfg.com/v1/oauth/revoke
  sources:
  - https://www.rmfg.com/docs/api.md
  - https://www.rmfg.com/docs/api/mcp
  - https://api.rmfg.com/.well-known/oauth-authorization-server
  tokenUrl: https://api.rmfg.com/v1/oauth/token
  token_lifetime: Access tokens last up to 15 minutes; connections expire after 30 days.
  type: oauth2
- evidence: For headless agents, CI, or clients without OAuth, create a key under Account → API keys and send it as a bearer token.
  header: Authorization
  how_to_obtain: Create a key under Account → API keys in the RMFG portal (managed via /v1/api-keys; agent OAuth credentials cannot manage API keys).
  location: header
  name: RMFG API Key
  scheme: bearer
  sources:
  - https://www.rmfg.com/docs/api/mcp
  type: http
- description: Returned by POST /v1/agent-projects; lets an anonymous agent quote and POST/GET/PATCH /v1/carts. POST /v1/agent-projects/connect moves the project into an account.
  header: X-RMFG-Project-Key
  in: header
  name: Temporary project key
  sources:
  - https://www.rmfg.com/docs/api/agent-projects
  type: apiKey
slug: rmfg-authentication
source_filename: rmfg-authentication.yml
source_heading: Authentication Profile
source_url: https://www.rmfg.com/docs/api.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://www.rmfg.com/docs/api.md\nsources:\n- https://www.rmfg.com/docs/api.md\n- https://www.rmfg.com/docs/api/mcp\n- https://www.rmfg.com/docs/api/agent-projects\n- https://api.rmfg.com/.well-known/oauth-authorization-server\ndocs: https://www.rmfg.com/docs/api\nsummary:\n  types:\n  - http\n  - oauth2\n  - apiKey\n  anonymous_access: true\n  note: >-\n    Quoting and cart preparation need no account. MCP begin_project on https://api.rmfg.com/mcp or\n    REST POST /v1/agent-projects returns a temporary project key (REST sends it as X-RMFG-Project-Key).\n    An account connection (OAuth access token or account API key, sent as Authorization: Bearer) is\n    only needed for POST /v1/carts/{id}/pay, for reading orders, and to save a temporary project to an account.\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'Preferred public API authentication: Authorization: Bearer <access token or API key>'\n\
  \  sources:\n  - openapi/rmfg-openapi.yml\n- name: RMFG OAuth (account connection)\n  type: oauth2\n  evidence: Clients with OAuth discover sign‑in automatically (protected‑resource metadata, dynamic client registration, and S256 PKCE).\n  flows:\n  - device_code\n  - authorization_code (PKCE S256)\n  - refresh_token\n  issuer: https://api.rmfg.com\n  authorizationUrl: https://api.rmfg.com/v1/oauth/authorize\n  tokenUrl: https://api.rmfg.com/v1/oauth/token\n  deviceAuthorizationUrl: https://api.rmfg.com/v1/oauth/device/code\n  registrationUrl: https://api.rmfg.com/v1/oauth/register\n  revocationUrl: https://api.rmfg.com/v1/oauth/revoke\n  client_secret: none issued (token_endpoint_auth_method none; public client_id rmfg-agent for device flow)\n  token_lifetime: Access tokens last up to 15 minutes; connections expire after 30 days.\n  refresh_note: Save the replacement refresh token every time. Reusing a consumed refresh token revokes the whole connection.\n  metadata: https://api.rmfg.com/.well-known/oauth-authorization-server\n\
  \  protected_resource: https://api.rmfg.com/.well-known/oauth-protected-resource\n  sources:\n  - https://www.rmfg.com/docs/api.md\n  - https://www.rmfg.com/docs/api/mcp\n  - https://api.rmfg.com/.well-known/oauth-authorization-server\n- name: RMFG API Key\n  type: http\n  scheme: bearer\n  location: header\n  header: Authorization\n  evidence: For headless agents, CI, or clients without OAuth, create a key under Account → API keys and send it as a bearer token.\n  how_to_obtain: Create a key under Account → API keys in the RMFG portal (managed via /v1/api-keys; agent OAuth credentials cannot manage API keys).\n  sources:\n  - https://www.rmfg.com/docs/api/mcp\n- name: Temporary project key\n  type: apiKey\n  in: header\n  header: X-RMFG-Project-Key\n  description: Returned by POST /v1/agent-projects; lets an anonymous agent quote and POST/GET/PATCH /v1/carts. POST /v1/agent-projects/connect moves the project into an account.\n  sources:\n  - https://www.rmfg.com/docs/api/agent-projects\n"
source_yaml_url: https://artifacts.apis.io/rmfg/authentication/rmfg-authentication.yml
summary_line: http/oauth2/apiKey · 4 schemes
tags:
- Company
- Manufacturing
- Sheet Metal
- Laser Cutting
- CAD
- Quoting
- MCP
- AI Agents
- Fabrication
---
