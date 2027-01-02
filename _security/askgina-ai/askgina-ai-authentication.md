---
anonymous_access: true
api_key_in: []
api_specs:
- filename: askgina-ai-archive-json-api-openapi.yml
  format: yaml
  label: Ask Gina Archive.json API
  slug: askgina-ai-archive-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-archive-json-api-openapi.yml
- filename: askgina-ai-data-hot-json-api-openapi.yml
  format: yaml
  label: Ask Gina Data Hot.json API
  slug: askgina-ai-data-hot-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-data-hot-json-api-openapi.yml
- filename: askgina-ai-data-json-api-openapi.yml
  format: yaml
  label: Ask Gina Data.json API
  slug: askgina-ai-data-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-data-json-api-openapi.yml
- filename: askgina-ai-search-api-openapi.yml
  format: yaml
  label: Ask Gina Search API
  slug: askgina-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-search-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ask Gina Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ask Gina declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Ask Gina
provider_slug: askgina-ai
scheme_count: 3
schemes:
- applies_to:
  - Gina Read MCP
  - Execution MCP
  authorization_endpoint: https://askgina.ai/ai/mcp/oauth/authorize
  dynamic_client_registration: true
  evidence: https://askgina.ai/.well-known/oauth-authorization-server (200, read anonymously)
  flows:
  - authorization_code
  - refresh_token
  issuer: https://askgina.ai
  name: Gina OAuth (MCP)
  registration_endpoint: https://askgina.ai/ai/mcp/oauth/register
  revocation_endpoint: https://askgina.ai/ai/mcp/oauth/revoke
  scopes:
  - tools:read
  - tools:execute
  token_endpoint: https://askgina.ai/ai/mcp/oauth/token
  type: oauth2
- applies_to:
  - Gina Read MCP
  - Execution MCP
  description: Generated in Agent Setup (https://askgina.ai/agent-setup) with access level Read-only or Full access. Tokens expire after 90 days and are revoked under Active Tokens -> Revoke.
  env_var: ASK_GINA_ACCESS_TOKEN (CLI/SDK)
  name: Manual Agent Setup token
  scheme: bearer
  type: http
- applies_to:
  - Cyber Public API
  description: Every public endpoint is a read-only GET. There is no key, no sign-up and no write API.
  name: Cyber Public API
  source: https://cyber.askgina.ai/api
  type: none
slug: askgina-ai-authentication
source_filename: askgina-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Ask Gina authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.askgina.ai/agents/authentication\ndocs: https://docs.askgina.ai/agents/authentication\nschemes:\n- type: oauth2\n  name: Gina OAuth (MCP)\n  flows:\n  - authorization_code\n  - refresh_token\n  issuer: https://askgina.ai\n  authorization_endpoint: https://askgina.ai/ai/mcp/oauth/authorize\n  token_endpoint: https://askgina.ai/ai/mcp/oauth/token\n  registration_endpoint: https://askgina.ai/ai/mcp/oauth/register\n  revocation_endpoint: https://askgina.ai/ai/mcp/oauth/revoke\n  dynamic_client_registration: true\n  scopes:\n  - tools:read\n  - tools:execute\n  evidence: https://askgina.ai/.well-known/oauth-authorization-server (200, read anonymously)\n  applies_to:\n  - Gina Read MCP\n  - Execution MCP\n- type: http\n  scheme: bearer\n  name: Manual Agent Setup token\n  description: Generated in Agent Setup (https://askgina.ai/agent-setup) with access level Read-only or Full access. Tokens\
  \ expire after 90 days and are revoked under Active Tokens -> Revoke.\n  env_var: ASK_GINA_ACCESS_TOKEN (CLI/SDK)\n  applies_to:\n  - Gina Read MCP\n  - Execution MCP\n- type: none\n  name: Cyber Public API\n  description: Every public endpoint is a read-only GET. There is no key, no sign-up and no write API.\n  source: https://cyber.askgina.ai/api\n  applies_to:\n  - Cyber Public API\n"
source_yaml_url: https://artifacts.apis.io/askgina-ai/authentication/askgina-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Cryptocurrency
- Trading
- Prediction Markets
- AI Agents
- MCP
- Finance
- Cybersecurity
- DeFi
---
