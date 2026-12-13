---
anonymous_access: false
api_key_in: []
api_specs:
- filename: promptot-com-openapi-generated.yml
  format: yaml
  label: PromptOT API
  slug: promptot-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptot-com/openapi/_ae-authored/promptot-com-openapi-generated.yml
auth_types: []
description: Authentication methods for PromptOT
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PromptOT Authentication
name_suffix: Authentication
oauth_flows: []
overview: PromptOT declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PromptOT
provider_slug: promptot-com
scheme_count: 2
schemes:
- authorize_url: https://www.promptot.com/oauth/authorize
  evidence: The hosted MCP server at https://mcp.promptot.com/mcp speaks OAuth 2.1 + PKCE.
  flows:
  - authorization_code
  how_to_obtain: Client opens a browser to the authorization endpoint with PKCE parameters and client_id, user consents, then exchanges the returned code at the token endpoint to receive a raw API key used as a bearer token.
  name: PromptOT OAuth
  scopes:
  - prompts:read
  - prompts:write
  - prompts:delete
  - blocks:read
  - blocks:write
  - variables:read
  - variables:write
  - versions:read
  - versions:write
  - versions:publish
  - test_cases:read
  - test_cases:write
  - evals:read
  - evals:run
  - playground:run
  - ai:import
  - ai:rewrite
  - ai:copilot
  - projects:read
  - gallery:read
  type: oauth2
- evidence: Authenticate requests using API keys passed in the Authorization header as a Bearer token.
  how_to_obtain: Create an API key in the PromptOT dashboard and use it as the Bearer token in the Authorization header.
  name: API Key
  type: http-bearer
slug: promptot-com-authentication
source_filename: promptot-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.promptot.com/docs/mcp/oauth
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.promptot.com/docs/mcp/oauth\nsources:\n- https://www.promptot.com/docs/mcp/oauth\n- https://www.promptot.com/docs/api\n- https://www.promptot.com/tools/token-counter\n- https://www.promptot.com/glossary/token-optimization\ndescription: Authentication methods for PromptOT\nschemes:\n- type: oauth2\n  name: PromptOT OAuth\n  evidence: The hosted MCP server at https://mcp.promptot.com/mcp speaks OAuth 2.1 + PKCE.\n  flows:\n  - authorization_code\n  authorize_url: https://www.promptot.com/oauth/authorize\n  scopes:\n  - prompts:read\n  - prompts:write\n  - prompts:delete\n  - blocks:read\n  - blocks:write\n  - variables:read\n  - variables:write\n  - versions:read\n  - versions:write\n  - versions:publish\n  - test_cases:read\n  - test_cases:write\n  - evals:read\n  - evals:run\n  - playground:run\n  - ai:import\n  - ai:rewrite\n  - ai:copilot\n  - projects:read\n  - gallery:read\n\
  \  how_to_obtain: Client opens a browser to the authorization endpoint with PKCE parameters and client_id, user consents, then exchanges the returned\n    code at the token endpoint to receive a raw API key used as a bearer token.\n- type: http-bearer\n  name: API Key\n  evidence: Authenticate requests using API keys passed in the Authorization header as a Bearer token.\n  how_to_obtain: Create an API key in the PromptOT dashboard and use it as the Bearer token in the Authorization header.\ndocs: https://www.promptot.com/docs/mcp/oauth\n"
source_yaml_url: https://artifacts.apis.io/promptot-com/authentication/promptot-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Platform
- Prompt Management
- Collaboration
- Developer Tools
---
