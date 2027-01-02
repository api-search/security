---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hindsight-chat-api-openapi.yml
  format: yaml
  label: Hindsight Chat API
  slug: hindsight-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-chat-api-openapi.yml
- filename: hindsight-deals-api-openapi.yml
  format: yaml
  label: Hindsight Deals API
  slug: hindsight-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-deals-api-openapi.yml
- filename: hindsight-documents-api-openapi.yml
  format: yaml
  label: Hindsight Documents API
  slug: hindsight-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-documents-api-openapi.yml
- filename: hindsight-interviews-api-openapi.yml
  format: yaml
  label: Hindsight Interviews API
  slug: hindsight-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-interviews-api-openapi.yml
- filename: hindsight-tools-api-openapi.yml
  format: yaml
  label: Hindsight Tools API
  slug: hindsight-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-tools-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Hindsight Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hindsight secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Hindsight
provider_slug: hindsight
scheme_count: 2
schemes:
- default_lifetime: 30 days
  description: 'API key from Hindsight Settings → API keys. Use `Authorization: Bearer YOUR_API_KEY`. Newly created keys begin with `hs_`; existing keys remain supported until rotated or expired.'
  key_prefix: hs_
  key_scoping: Each key is tied to the organization in which it was created, its creator's current organization role, its explicit API-key scopes, and an optional expiry date. Scopes can only reduce access.
  lifetimes:
  - 7 days
  - 30 days
  - 90 days
  - 1 year
  - Never
  name: bearerAuth
  rotation: Create a replacement key before the old key expires, update the external integration, verify it works, then revoke the old key. Revocation takes effect immediately.
  scheme: bearer
  shown_once: true
  sources:
  - openapi/hindsight-openapi.yml
  - https://docs.usehindsight.com/integrations/api
  surface: REST API (https://app.usehindsight.com/api/v1) and MCP (https://app.usehindsight.com/api/mcp)
  type: http
- description: OAuth / browser sign-in is the primary sign-in method for the remote MCP server (since MCP 2.0); the user signs in to Hindsight and selects a workspace. An API key is the alternative for clients that use bearer-token authentication. No OAuth flow URLs are documented publicly.
  name: mcpOAuth
  sources:
  - https://docs.usehindsight.com/integrations/mcp
  - https://docs.usehindsight.com/release-notes/mcp-2.0
  surface: MCP only (https://app.usehindsight.com/api/mcp)
  type: oauth2
slug: hindsight-authentication
source_filename: hindsight-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.usehindsight.com/integrations/api\ndocs: https://docs.usehindsight.com/integrations/api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  surface: REST API (https://app.usehindsight.com/api/v1) and MCP (https://app.usehindsight.com/api/mcp)\n  description: 'API key from Hindsight Settings → API keys. Use `Authorization: Bearer YOUR_API_KEY`.\n    Newly created keys begin with `hs_`; existing keys remain supported until rotated or expired.'\n  key_prefix: hs_\n  key_scoping: Each key is tied to the organization in which it was created, its creator's current organization\n    role, its explicit API-key scopes, and an optional expiry date. Scopes can only reduce access.\n  lifetimes: [7 days, 30 days, 90 days, 1 year, Never]\n  default_lifetime: 30 days\n  rotation: Create a replacement key before the old key expires, update the external integration, verify\
  \ it\n    works, then revoke the old key. Revocation takes effect immediately.\n  shown_once: true\n  sources:\n  - openapi/hindsight-openapi.yml\n  - https://docs.usehindsight.com/integrations/api\n- name: mcpOAuth\n  type: oauth2\n  surface: MCP only (https://app.usehindsight.com/api/mcp)\n  description: OAuth / browser sign-in is the primary sign-in method for the remote MCP server (since MCP 2.0);\n    the user signs in to Hindsight and selects a workspace. An API key is the alternative for clients that use\n    bearer-token authentication. No OAuth flow URLs are documented publicly.\n  sources:\n  - https://docs.usehindsight.com/integrations/mcp\n  - https://docs.usehindsight.com/release-notes/mcp-2.0\nsso:\n- name: Okta SSO\n  docs: https://docs.usehindsight.com/integrations/okta-sso\n  note: Application sign-in (workspace SSO), not an API credential.\n"
source_yaml_url: https://artifacts.apis.io/hindsight/authentication/hindsight-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Sales
- Revenue Intelligence
- Win-Loss Analysis
- Competitive Intelligence
- AI Agents
- MCP
- Go-To-Market
---
