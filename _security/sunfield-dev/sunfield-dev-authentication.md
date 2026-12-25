---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sunfield-dev-account-billing-api-openapi.yml
  format: yaml
  label: Sunfield Account & Billing API
  slug: sunfield-dev-account-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunfield-dev/openapi/sunfield-dev-account-billing-api-openapi.yml
- filename: sunfield-dev-cc0-assets-api-openapi.yml
  format: yaml
  label: Sunfield CC0 Assets API
  slug: sunfield-dev-cc0-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunfield-dev/openapi/sunfield-dev-cc0-assets-api-openapi.yml
- filename: sunfield-dev-inspection-export-api-openapi.yml
  format: yaml
  label: Sunfield Inspection & Export API
  slug: sunfield-dev-inspection-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunfield-dev/openapi/sunfield-dev-inspection-export-api-openapi.yml
- filename: sunfield-dev-mcp-api-openapi.yml
  format: yaml
  label: Sunfield MCP API
  slug: sunfield-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunfield-dev/openapi/sunfield-dev-mcp-api-openapi.yml
- filename: sunfield-dev-rendering-jobs-api-openapi.yml
  format: yaml
  label: Sunfield Rendering & Jobs API
  slug: sunfield-dev-rendering-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunfield-dev/openapi/sunfield-dev-rendering-jobs-api-openapi.yml
- filename: sunfield-dev-session-files-api-openapi.yml
  format: yaml
  label: Sunfield Session Files API
  slug: sunfield-dev-session-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunfield-dev/openapi/sunfield-dev-session-files-api-openapi.yml
- filename: sunfield-dev-sessions-api-openapi.yml
  format: yaml
  label: Sunfield Sessions API
  slug: sunfield-dev-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunfield-dev/openapi/sunfield-dev-sessions-api-openapi.yml
- filename: sunfield-dev-system-api-openapi.yml
  format: yaml
  label: Sunfield System API
  slug: sunfield-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunfield-dev/openapi/sunfield-dev-system-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sunfield Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sunfield secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Sunfield
provider_slug: sunfield-dev
scheme_count: 2
schemes:
- bearerFormat: sunfield_sk_...
  description: Bearer API key (instant $1.00 free trial at https://sunfield.dev/start or POST /v1/signup).
  env_var: SUNFIELD_API_KEY
  header: 'Authorization: Bearer $SUNFIELD_API_KEY'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/sunfield-dev-openapi.yml
  - https://sunfield.dev/llms-full.txt
  type: http
- applies_to: Hosted Remote MCP server https://sunfield.dev/mcp
  declared_in_openapi: false
  description: Remote MCP uses OAuth 2.1 with PKCE (S256). Claude Code connects with one command ("1-command OAuth 2.1 — zero API key paste required"); a Bearer API key header is the documented alternative for CI / headless scripts. MCP OAuth tokens carry the prefix sunfield_mcp_.
  name: MCP OAuth 2.1
  pkce: S256
  sources:
  - https://sunfield.dev/security
  - https://sunfield.dev/llms-full.txt
  token_prefix: sunfield_mcp_
  type: oauth2
slug: sunfield-dev-authentication
source_filename: sunfield-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://sunfield.dev/llms-full.txt\ndocs: https://sunfield.dev/llms-full.txt\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: sunfield_sk_...\n  description: Bearer API key (instant $1.00 free trial at https://sunfield.dev/start or POST /v1/signup).\n  header: 'Authorization: Bearer $SUNFIELD_API_KEY'\n  env_var: SUNFIELD_API_KEY\n  sources:\n  - openapi/sunfield-dev-openapi.yml\n  - https://sunfield.dev/llms-full.txt\n- name: MCP OAuth 2.1\n  type: oauth2\n  applies_to: Hosted Remote MCP server https://sunfield.dev/mcp\n  description: Remote MCP uses OAuth 2.1 with PKCE (S256). Claude Code connects with one command\n    (\"1-command OAuth 2.1 — zero API key paste required\"); a Bearer API key header is the documented\n    alternative for CI / headless scripts. MCP OAuth tokens carry the prefix sunfield_mcp_.\n  token_prefix: sunfield_mcp_\n  pkce: S256\n\
  \  declared_in_openapi: false\n  sources:\n  - https://sunfield.dev/security\n  - https://sunfield.dev/llms-full.txt\ncredential_storage: API keys (sunfield_sk_...) and MCP OAuth tokens (sunfield_mcp_...) are stored exclusively\n  as SHA-256 hashes (per https://sunfield.dev/security).\nnote: The OAuth 2.1 flow is documented only for the MCP server and is not declared as a securityScheme\n  in the OpenAPI, so no scopes artifact is derived. Authentication/signup endpoints were read from docs\n  only, never called.\n"
source_yaml_url: https://artifacts.apis.io/sunfield-dev/authentication/sunfield-dev-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Blender
- 3D Rendering
- GPU Compute
- Sandboxes
- MCP
- AI Agents
- Synthetic Data
---
