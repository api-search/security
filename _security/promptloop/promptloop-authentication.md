---
anonymous_access: false
api_key_in: []
api_specs:
- filename: promptloop-batches-api-openapi.yml
  format: yaml
  label: PromptLoop Batches API
  slug: promptloop-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptloop/openapi/promptloop-batches-api-openapi.yml
- filename: promptloop-company-lists-api-openapi.yml
  format: yaml
  label: PromptLoop Company Lists API
  slug: promptloop-company-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptloop/openapi/promptloop-company-lists-api-openapi.yml
- filename: promptloop-tasks-api-openapi.yml
  format: yaml
  label: PromptLoop Tasks API
  slug: promptloop-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptloop/openapi/promptloop-tasks-api-openapi.yml
- filename: promptloop-team-api-openapi.yml
  format: yaml
  label: PromptLoop Team API
  slug: promptloop-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptloop/openapi/promptloop-team-api-openapi.yml
auth_types: []
description: PromptLoop REST API uses an x-api-key header; the MCP server uses OAuth 2.1 with PKCE and Dynamic Client Registration.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PromptLoop Authentication
name_suffix: Authentication
oauth_flows: []
overview: PromptLoop declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PromptLoop
provider_slug: promptloop
scheme_count: 2
schemes:
- applies_to: REST API (https://api.promptloop.com)
  evidence: Include your API key in the `x-api-key` header of all requests.
  how_to_obtain: Create a key on the API settings page (promptloop.com/account/settings); it is shown only once and PromptLoop does not store it.
  in: header
  name: x-api-key
  source: https://docs.promptloop.com/get-started/api-overview.md
  spec_scheme: components.securitySchemes.x-api-key
  type: apiKey
- applies_to: MCP server (https://promptloop.com/mcp)
  evidence: The transport is **Streamable HTTP** and auth is **OAuth 2.1** (PKCE + Dynamic Client Registration).
  flows:
  - authorization_code
  how_to_obtain: Connect via the MCP server URL; a browser window opens for OAuth login and consent.
  name: OAuth 2.1 (PKCE + Dynamic Client Registration)
  type: oauth2
slug: promptloop-authentication
source_filename: promptloop-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.promptloop.com/get-started/quickstart.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.promptloop.com/get-started/quickstart.md\nsources:\n- https://docs.promptloop.com/get-started/quickstart.md\n- https://docs.promptloop.com/get-started/cli-quickstart.md\n- https://docs.promptloop.com/get-started/mcp-quickstart.md\n- https://www.promptloop.com/docs/getting-started\n- https://docs.promptloop.com/get-started/api-overview.md\ndescription: PromptLoop REST API uses an x-api-key header; the MCP server uses OAuth\n  2.1 with PKCE and Dynamic Client Registration.\nschemes:\n- type: apiKey\n  name: x-api-key\n  in: header\n  applies_to: REST API (https://api.promptloop.com)\n  evidence: Include your API key in the `x-api-key` header of all requests.\n  how_to_obtain: Create a key on the API settings page (promptloop.com/account/settings);\n    it is shown only once and PromptLoop does not store it.\n  source: https://docs.promptloop.com/get-started/api-overview.md\n\
  \  spec_scheme: components.securitySchemes.x-api-key\n- type: oauth2\n  name: OAuth 2.1 (PKCE + Dynamic Client Registration)\n  evidence: The transport is **Streamable HTTP** and auth is **OAuth 2.1** (PKCE +\n    Dynamic Client Registration).\n  flows:\n  - authorization_code\n  how_to_obtain: Connect via the MCP server URL; a browser window opens for OAuth\n    login and consent.\n  applies_to: MCP server (https://promptloop.com/mcp)\ndocs: https://docs.promptloop.com/get-started/quickstart.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\noauth_metadata: https://www.promptloop.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/promptloop/authentication/promptloop-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Data Enrichment
- Sales Intelligence
- Web Scraping
- Go-To-Market
- Batch Processing
- MCP
---
