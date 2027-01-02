---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thirdlayer-agents-api-openapi.yml
  format: yaml
  label: ThirdLayer Agents API
  slug: thirdlayer-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-agents-api-openapi.yml
- filename: thirdlayer-cards-api-openapi.yml
  format: yaml
  label: ThirdLayer Cards API
  slug: thirdlayer-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-cards-api-openapi.yml
- filename: thirdlayer-datasets-api-openapi.yml
  format: yaml
  label: ThirdLayer Datasets API
  slug: thirdlayer-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-datasets-api-openapi.yml
- filename: thirdlayer-identity-api-openapi.yml
  format: yaml
  label: ThirdLayer Identity API
  slug: thirdlayer-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-identity-api-openapi.yml
- filename: thirdlayer-knowledge-api-openapi.yml
  format: yaml
  label: ThirdLayer Knowledge API
  slug: thirdlayer-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-knowledge-api-openapi.yml
- filename: thirdlayer-objects-api-openapi.yml
  format: yaml
  label: ThirdLayer Objects API
  slug: thirdlayer-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-objects-api-openapi.yml
- filename: thirdlayer-observations-api-openapi.yml
  format: yaml
  label: ThirdLayer Observations API
  slug: thirdlayer-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-observations-api-openapi.yml
- filename: thirdlayer-pending-actions-api-openapi.yml
  format: yaml
  label: ThirdLayer Pending Actions API
  slug: thirdlayer-pending-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-pending-actions-api-openapi.yml
- filename: thirdlayer-records-api-openapi.yml
  format: yaml
  label: ThirdLayer Records API
  slug: thirdlayer-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-records-api-openapi.yml
- filename: thirdlayer-scopes-api-openapi.yml
  format: yaml
  label: ThirdLayer Scopes API
  slug: thirdlayer-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-scopes-api-openapi.yml
- filename: thirdlayer-sql-api-openapi.yml
  format: yaml
  label: ThirdLayer SQL API
  slug: thirdlayer-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-sql-api-openapi.yml
- filename: thirdlayer-views-api-openapi.yml
  format: yaml
  label: ThirdLayer Views API
  slug: thirdlayer-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdlayer/openapi/thirdlayer-views-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ThirdLayer Authentication
name_suffix: Authentication
oauth_flows: []
overview: ThirdLayer secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ThirdLayer
provider_slug: thirdlayer
scheme_count: 2
schemes:
- api_key:
    created_in: Dex -> Settings -> MCP & APIs -> API keys
    format: dex_wk.<tenant>.<secret>
    note: Agents and knowledge endpoints need a personal API key; OAuth apps cannot call them (SDK README).
  description: 'Bearer token: a personal API key or an OAuth 2.1 access token.'
  name: Bearer
  scheme: bearer
  sources:
  - openapi/thirdlayer-dex-openapi.yml
  type: http
- access_token_lifetime: 5-min tokens auto-refreshed by the SDK (README)
  authorization_endpoint: https://app.joindex.com/oauth/authorize
  client_types:
  - public SPA with PKCE (no secret)
  - confidential server app with client_secret
  discovery:
  - https://app.joindex.com/.well-known/oauth-authorization-server
  - https://app.joindex.com/api/v1/oauth/metadata
  flows:
  - authorization_code
  name: OAuth 2.1 (Sign in with Dex)
  pkce: S256
  provider: WorkOS Connect (per oauth.metadata description)
  registration_endpoint: https://app.joindex.com/oauth/register
  revocation_endpoint: https://app.joindex.com/oauth/revoke
  sources:
  - https://registry.npmjs.org/@thirdlayer/dex
  token_endpoint: https://app.joindex.com/oauth/token
  type: oauth2
slug: thirdlayer-authentication
source_filename: thirdlayer-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/thirdlayer-dex-openapi.yml\n- https://registry.npmjs.org/@thirdlayer/dex\n- https://app.joindex.com/.well-known/oauth-authorization-server\n- https://app.joindex.com/api/v1/oauth/metadata\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: Bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/thirdlayer-dex-openapi.yml\n  description: 'Bearer token: a personal API key or an OAuth 2.1 access token.'\n  api_key:\n    format: dex_wk.<tenant>.<secret>\n    created_in: Dex -> Settings -> MCP & APIs -> API keys\n    note: Agents and knowledge endpoints need a personal API key; OAuth apps cannot call them (SDK README).\n- name: OAuth 2.1 (Sign in with Dex)\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_endpoint: https://app.joindex.com/oauth/authorize\n  token_endpoint: https://app.joindex.com/oauth/token\n  revocation_endpoint: https://app.joindex.com/oauth/revoke\n\
  \  registration_endpoint: https://app.joindex.com/oauth/register\n  discovery:\n  - https://app.joindex.com/.well-known/oauth-authorization-server\n  - https://app.joindex.com/api/v1/oauth/metadata\n  provider: WorkOS Connect (per oauth.metadata description)\n  access_token_lifetime: 5-min tokens auto-refreshed by the SDK (README)\n  client_types:\n  - public SPA with PKCE (no secret)\n  - confidential server app with client_secret\n  sources:\n  - https://registry.npmjs.org/@thirdlayer/dex\ndocs: https://docs.joindex.com/\n"
source_yaml_url: https://artifacts.apis.io/thirdlayer/authentication/thirdlayer-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Workflow Automation
- Knowledge Management
- MCP
- Productivity
---
