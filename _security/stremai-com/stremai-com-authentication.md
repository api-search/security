---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stremai-com-admin-api-openapi.yml
  format: yaml
  label: StremAI Admin API
  slug: stremai-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-admin-api-openapi.yml
- filename: stremai-com-auth-api-openapi.yml
  format: yaml
  label: StremAI Auth API
  slug: stremai-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-auth-api-openapi.yml
- filename: stremai-com-dashboard-api-openapi.yml
  format: yaml
  label: StremAI Dashboard API
  slug: stremai-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-dashboard-api-openapi.yml
- filename: stremai-com-health-api-openapi.yml
  format: yaml
  label: StremAI Health API
  slug: stremai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-health-api-openapi.yml
- filename: stremai-com-models-api-openapi.yml
  format: yaml
  label: StremAI Models API
  slug: stremai-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-models-api-openapi.yml
- filename: stremai-com-strem-ai-api-openapi.yml
  format: yaml
  label: StremAI Strem AI API
  slug: stremai-com-strem-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-strem-ai-api-openapi.yml
- filename: stremai-com-tenants-api-openapi.yml
  format: yaml
  label: StremAI Tenants API
  slug: stremai-com-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-tenants-api-openapi.yml
- filename: stremai-com-waitlist-api-openapi.yml
  format: yaml
  label: StremAI Waitlist API
  slug: stremai-com-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-waitlist-api-openapi.yml
- filename: stremai-com-chat-completions-api-openapi.yml
  format: yaml
  label: StremAI Chat Completions API
  slug: stremai-com-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-chat-completions-api-openapi.yml
auth_types: []
description: Authentication methods documented for StremAI
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: StremAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: StremAI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: StremAI
provider_slug: stremai-com
scheme_count: 1
schemes:
- authorize_url: /oauth/authorize
  evidence: StremAI supports OAuth 2.1 over MCP HTTP. Point your client at https://stremai.com/api/mcp with no API key. The client performs Dynamic Client Registration automatically, opens a browser to StremAI for consent, and receives a short-lived token.
  flows:
  - authorization_code
  how_to_obtain: Dynamic Client Registration via POST /oauth/register (no authentication) returns a public client_id; then run the authorization‑code flow with PKCE S256 to obtain an access token from /oauth/token.
  name: OAuth 2.1
  scopes:
  - read
  - write
  - admin
  type: oauth2
slug: stremai-com-authentication
source_filename: stremai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://stremai.com/docs/oauth
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://stremai.com/docs/oauth\nsources:\n- https://stremai.com/docs/oauth\n- https://stremai.com/docs/local-models\n- https://stremai.com/docs/openclaw\n- https://stremai.com/docs/hermes\ndescription: Authentication methods documented for StremAI\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: StremAI supports OAuth 2.1 over MCP HTTP. Point your client at https://stremai.com/api/mcp with no API key. The client performs Dynamic\n    Client Registration automatically, opens a browser to StremAI for consent, and receives a short-lived token.\n  flows:\n  - authorization_code\n  authorize_url: /oauth/authorize\n  scopes:\n  - read\n  - write\n  - admin\n  how_to_obtain: Dynamic Client Registration via POST /oauth/register (no authentication) returns a public client_id; then run the authorization‑code\n    flow with PKCE S256 to obtain an access token from /oauth/token.\n\
  docs: https://stremai.com/docs/oauth\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/stremai-com/authentication/stremai-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Memory
- Collaboration
- Developer Tools
---
