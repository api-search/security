---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xcut-ai-claude-api-openapi.yml
  format: yaml
  label: XCut AI Claude API
  slug: xcut-ai-claude-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-claude-api-openapi.yml
- filename: xcut-ai-healthz-api-openapi.yml
  format: yaml
  label: XCut AI Healthz API
  slug: xcut-ai-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-healthz-api-openapi.yml
- filename: xcut-ai-mcp-api-openapi.yml
  format: yaml
  label: XCut AI MCP API
  slug: xcut-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-mcp-api-openapi.yml
- filename: xcut-ai-well-known-api-openapi.yml
  format: yaml
  label: XCut AI .well Known API
  slug: xcut-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-well-known-api-openapi.yml
auth_types: []
description: XCut AI supports OAuth 2.1 authorization code flow with PKCE and personal API keys used as bearer tokens.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: XCut AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: XCut AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: XCut AI
provider_slug: xcut-ai
scheme_count: 2
schemes:
- authorize_url: https://mcp.xcut.ai/oauth/authorize
  evidence: OAuth 2.1 authorization code with PKCE (S256). Public clients register dynamically at the registration endpoint or present a client ID metadata document.
  flows:
  - authorizationCode
  how_to_obtain: Public clients register dynamically at the registration endpoint or present a client ID metadata document, then perform the authorization code with PKCE flow to receive a bearer token.
  name: oauth2
  scopes:
  - xcut.read
  - xcut.write
  - offline_access
  token_url: https://mcp.xcut.ai/oauth/token
  type: oauth2
- evidence: 'Personal API key created in XCut AI under Settings → Connected apps (prefix xcut_sk_), sent as Authorization: Bearer <key>.'
  header: Authorization
  how_to_obtain: Create a personal API key in the XCut AI app under Settings → Connected apps; keys start with xcut_sk_.
  location: header
  name: apiKey
  type: http-bearer
slug: xcut-ai-authentication
source_filename: xcut-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://xcut.ai/openapi.json
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://xcut.ai/openapi.json\nsources:\n- https://xcut.ai/openapi.json\n- https://xcut.ai/developers\n- https://xcut.ai/mcp\ndescription: XCut AI supports OAuth 2.1 authorization code flow with PKCE and personal API keys used as bearer tokens.\nschemes:\n- type: oauth2\n  name: oauth2\n  evidence: OAuth 2.1 authorization code with PKCE (S256). Public clients register dynamically at the registration endpoint or present a client\n    ID metadata document.\n  flows:\n  - authorizationCode\n  token_url: https://mcp.xcut.ai/oauth/token\n  authorize_url: https://mcp.xcut.ai/oauth/authorize\n  scopes:\n  - xcut.read\n  - xcut.write\n  - offline_access\n  how_to_obtain: Public clients register dynamically at the registration endpoint or present a client ID metadata document, then perform the authorization\n    code with PKCE flow to receive a bearer token.\n- type: http-bearer\n  name:\
  \ apiKey\n  evidence: 'Personal API key created in XCut AI under Settings → Connected apps (prefix xcut_sk_), sent as Authorization: Bearer <key>.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a personal API key in the XCut AI app under Settings → Connected apps; keys start with xcut_sk_.\ndocs: https://xcut.ai/openapi.json\n"
source_yaml_url: https://artifacts.apis.io/xcut-ai/authentication/xcut-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Content Creation
- Marketing
- Social Media
- Automation
- Company
---
