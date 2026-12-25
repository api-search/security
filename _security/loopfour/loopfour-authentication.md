---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: loopfour-agents-api-openapi.yml
  format: yaml
  label: Loopfour Agents API
  slug: loopfour-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-agents-api-openapi.yml
- filename: loopfour-blocks-api-openapi.yml
  format: yaml
  label: Loopfour Blocks API
  slug: loopfour-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-blocks-api-openapi.yml
- filename: loopfour-connections-api-openapi.yml
  format: yaml
  label: Loopfour Connections API
  slug: loopfour-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-connections-api-openapi.yml
- filename: loopfour-runs-api-openapi.yml
  format: yaml
  label: Loopfour Runs API
  slug: loopfour-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-runs-api-openapi.yml
- filename: loopfour-secrets-api-openapi.yml
  format: yaml
  label: Loopfour Secrets API
  slug: loopfour-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-secrets-api-openapi.yml
- filename: loopfour-tables-api-openapi.yml
  format: yaml
  label: Loopfour Tables API
  slug: loopfour-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-tables-api-openapi.yml
- filename: loopfour-webhooks-api-openapi.yml
  format: yaml
  label: Loopfour Webhooks API
  slug: loopfour-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-webhooks-api-openapi.yml
- filename: loopfour-workflows-api-openapi.yml
  format: yaml
  label: Loopfour Workflows API
  slug: loopfour-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopfour/openapi/loopfour-workflows-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Loopfour Authentication
name_suffix: Authentication
oauth_flows: []
overview: Loopfour secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Loopfour
provider_slug: loopfour
scheme_count: 2
schemes:
- description: Every request to the Loopfour API carries an API key in the x-api-key header. A key belongs to one company and holds a list of scopes. Keys start with wfk_live_ or wfk_test_, followed by 32 random characters; a header in any other shape is refused with 401 "Invalid API key format".
  in: header
  key_management:
    created_in: Studio, Settings > API keys (only by a signed-in person; API create requests get 403 BROWSER_REQUIRED, MCP clients get 403 OBO_ROUTE_NOT_ALLOWED)
    default_expiration: 1 year
    expiration_options:
    - 1 week
    - 1 month
    - 3 months
    - 6 months
    - 1 year
    - 3 years
    - Never
    list: GET /auth/api-keys
    revoke: DELETE /auth/api-keys/:id
    stored_as: hash plus the first few characters
    studio_default_scopes:
    - workflows:read
    - workflows:write
    - workflows:execute
    - connections:read
    - connections:write
    - runs:read
    - runs:write
    - webhooks:manage
  key_prefixes:
  - wfk_live_
  - wfk_test_
  name: ApiKeyAuth
  parameter: x-api-key
  scopes: scopes/loopfour-scopes.yml
  sources:
  - openapi/loopfour-openapi.yml
  - https://loopfour.ai/docs/developers/authentication
  type: apiKey
- applies_to: https://mcp.loopfour.ai/mcp
  description: The MCP server at https://mcp.loopfour.ai/mcp is used with the person's own sign-in instead of an API key (Claude Code /mcp Authenticate; Codex shows Auth OAuth after `codex mcp login loopfour`). The connection works in the one company picked at sign-in. Not declared in the OpenAPI.
  name: MCP OAuth sign-in
  sources:
  - https://loopfour.ai/docs/developers/mcp
  type: oauth2
slug: loopfour-authentication
source_filename: loopfour-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://loopfour.ai/docs/developers/authentication\ndocs: https://loopfour.ai/docs/developers/authentication\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: >-\n    Every request to the Loopfour API carries an API key in the x-api-key header. A key belongs\n    to one company and holds a list of scopes. Keys start with wfk_live_ or wfk_test_, followed by\n    32 random characters; a header in any other shape is refused with 401 \"Invalid API key format\".\n  key_prefixes: [wfk_live_, wfk_test_]\n  key_management:\n    created_in: Studio, Settings > API keys (only by a signed-in person; API create requests get 403 BROWSER_REQUIRED, MCP clients get 403 OBO_ROUTE_NOT_ALLOWED)\n    expiration_options: [1 week, 1 month, 3 months, 6 months, 1 year, 3 years, Never]\n    default_expiration: 1 year\n    studio_default_scopes:\
  \ [workflows:read, workflows:write, workflows:execute, connections:read, connections:write, runs:read, runs:write, webhooks:manage]\n    list: GET /auth/api-keys\n    revoke: DELETE /auth/api-keys/:id\n    stored_as: hash plus the first few characters\n  scopes: scopes/loopfour-scopes.yml\n  sources:\n  - openapi/loopfour-openapi.yml\n  - https://loopfour.ai/docs/developers/authentication\n- name: MCP OAuth sign-in\n  type: oauth2\n  description: >-\n    The MCP server at https://mcp.loopfour.ai/mcp is used with the person's own sign-in instead of\n    an API key (Claude Code /mcp Authenticate; Codex shows Auth OAuth after `codex mcp login loopfour`).\n    The connection works in the one company picked at sign-in. Not declared in the OpenAPI.\n  applies_to: https://mcp.loopfour.ai/mcp\n  sources:\n  - https://loopfour.ai/docs/developers/mcp\nerrors:\n- {status: 401, code: UNAUTHORIZED, when: 'No key or session, wrong format, unknown or revoked, or expired (API key has expired)'}\n- {status:\
  \ 403, code: FORBIDDEN, when: 'Key valid but lacks the scope; message names it, e.g. Missing required scopes: workflows:execute'}\n- {status: 403, code: BROWSER_REQUIRED, when: 'A request to create an API key that did not come from a signed-in person in Studio'}\n"
source_yaml_url: https://artifacts.apis.io/loopfour/authentication/loopfour-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Finance Automation
- AI Agents
- Accounts Receivable
- Revenue Recognition
- Financial Close
- ERP Integration
- MCP
---
