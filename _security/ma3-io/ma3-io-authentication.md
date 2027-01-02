---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ma3-io-commons-api-openapi.yml
  format: yaml
  label: ma3 Commons API
  slug: ma3-io-commons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-commons-api-openapi.yml
- filename: ma3-io-meta-api-openapi.yml
  format: yaml
  label: ma3 Meta API
  slug: ma3-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-meta-api-openapi.yml
- filename: ma3-io-nlweb-api-openapi.yml
  format: yaml
  label: ma3 NL Web API
  slug: ma3-io-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-nlweb-api-openapi.yml
- filename: ma3-io-workspace-api-openapi.yml
  format: yaml
  label: ma3 Workspace API
  slug: ma3-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-workspace-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: ma3 Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: ma3 secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: ma3
provider_slug: ma3-io
scheme_count: 2
schemes:
- description: Self-serve ma3k_ API key from /settings/keys or an OAuth 2.0 access token.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/ma3-io-openapi.yml
  type: http
- description: OAuth 2.0 Authorization Code + PKCE S256 with Dynamic Client Registration (/oauth/register).
  flows:
  - authorizationUrl: https://ma3.io/oauth/authorize
    flow: authorizationCode
    scopes: 3
    tokenUrl: https://ma3.io/oauth/token
  name: OAuth2
  sources:
  - openapi/ma3-io-openapi.yml
  type: oauth2
slug: ma3-io-authentication
source_filename: ma3-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/ma3-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Self-serve ma3k_ API key from /settings/keys or an OAuth 2.0 access token.\n  sources:\n  - openapi/ma3-io-openapi.yml\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://ma3.io/oauth/authorize\n    tokenUrl: https://ma3.io/oauth/token\n    scopes: 3\n  description: OAuth 2.0 Authorization Code + PKCE S256 with Dynamic Client Registration (/oauth/register).\n  sources:\n  - openapi/ma3-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ma3-io/authentication/ma3-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- AI Agents
- Agent Memory
- MCP
- Knowledge Base
- Debugging
- Developer Tools
---
