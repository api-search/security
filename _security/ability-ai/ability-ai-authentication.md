---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ability-ai-openapi-generated.yml
  format: yaml
  label: Trinity API
  slug: ability-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ability-ai/openapi/_ae-authored/ability-ai-openapi-generated.yml
auth_types:
- http-bearer
description: Ability (Trinity) authentication methods
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Ability AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ability AI secures its APIs with http-bearer across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Ability AI
provider_slug: ability-ai
scheme_count: 3
schemes:
- evidence: Admin login using form-encoded POST (not JSON). Returns a JWT bearer token.
  header: Authorization
  how_to_obtain: 'POST /api/token with form fields username and password returns {"access_token": "...", "token_type": "bearer"}'
  location: header
  name: Admin password login
  type: http-bearer
- evidence: 'Step 2: Verify the code and receive a JWT token on success.'
  header: Authorization
  how_to_obtain: 'POST /api/auth/email/request to get a code, then POST /api/auth/email/verify with email and code returns {"access_token": "...", "token_type": "bearer"}'
  location: header
  name: Email verification login
  type: http-bearer
- evidence: Keys prefixed with trinity_mcp_ also work as Bearer tokens.
  header: Authorization
  how_to_obtain: Create an MCP API key in Settings → MCP Keys; the key string (prefixed with trinity_mcp_) is used directly as a Bearer token.
  location: header
  name: MCP API key
  type: http-bearer
slug: ability-ai-authentication
source_filename: ability-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.ability.ai/api-reference/authentication
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.ability.ai/api-reference/authentication\nsources:\n- https://docs.ability.ai/api-reference/authentication\n- https://docs.ability.ai/guides/oauth-credentials\n- https://docs.ability.ai/guides/subscription-credentials\n- https://docs.ability.ai/faq/credentials-and-subscriptions\ndescription: Ability (Trinity) authentication methods\nschemes:\n- type: http-bearer\n  name: Admin password login\n  evidence: Admin login using form-encoded POST (not JSON). Returns a JWT bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: 'POST /api/token with form fields username and password returns {\"access_token\": \"...\", \"token_type\": \"bearer\"}'\n- type: http-bearer\n  name: Email verification login\n  evidence: 'Step 2: Verify the code and receive a JWT token on success.'\n  location: header\n  header: Authorization\n  how_to_obtain: 'POST /api/auth/email/request\
  \ to get a code, then POST /api/auth/email/verify with email and code returns {\"access_token\": \"...\",\n    \"token_type\": \"bearer\"}'\n- type: http-bearer\n  name: MCP API key\n  evidence: Keys prefixed with trinity_mcp_ also work as Bearer tokens.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an MCP API key in Settings → MCP Keys; the key string (prefixed with trinity_mcp_) is used directly as a Bearer token.\nnote: No OAuth2 flows are defined for the API; the OAuth helper described on the OAuth Credentials page only builds provider authorization URLs\n  and does not constitute an authentication scheme for the Trinity API itself.\ndocs: https://docs.ability.ai/api-reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/ability-ai/authentication/ability-ai-authentication.yml
summary_line: http-bearer · 3 schemes
tags:
- Company
- AI Agents
- Agent Orchestration
- MCP
- Open Source
- Self-Hosted
- Automation
- Artificial Intelligence
---
