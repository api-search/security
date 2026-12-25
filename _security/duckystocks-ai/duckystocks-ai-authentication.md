---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Ducky Stocks Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ducky Stocks declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Ducky Stocks
provider_slug: duckystocks-ai
scheme_count: 4
schemes:
- applies_to: https://api.duckystocks.ai/mcp?profile=research
  description: Public Research MCP (no login or API key for public disclosures)
  name: none (keyless research profile)
  type: none
- applies_to: https://api.duckystocks.ai/mcp
  authorization_endpoint: https://api.duckystocks.ai/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  dynamic_client_registration: true
  evidence: https://api.duckystocks.ai/.well-known/oauth-authorization-server
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.duckystocks.ai
  name: oauth2
  pkce: S256
  registration_endpoint: https://api.duckystocks.ai/oauth/register
  revocation_endpoint: https://api.duckystocks.ai/oauth/revoke
  scopes:
  - read
  - write:watchlist
  - write:follows
  - write:holdings
  - write:alerts
  token_endpoint: https://api.duckystocks.ai/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
  version: OAuth 2.1
- applies_to: https://api.duckystocks.ai/mcp
  description: 'Signed-in members can create revocable dk_live_* API keys inside Ducky Signal Studio (Connect AI → API Key) ... then pass Authorization: Bearer dk_live_... or X-API-Key: dk_live_... to https://api.duckystocks.ai/mcp.'
  evidence: https://duckystocks.ai/skill.md
  headers:
  - Authorization (Bearer)
  - X-API-Key
  in: header
  key_prefix: dk_live_
  name: dk_live API key
  type: apiKey
- applies_to: https://api.duckystocks.ai (member HTTP routes /studio/*, /signal-playbooks*)
  description: These member routes require an existing Ducky website session, supplied by its authenticated client. An MCP OAuth access token is scoped to /mcp; it is not a general HTTP API key.
  evidence: https://duckystocks.ai/en/developers/
  name: website session
  type: session
slug: duckystocks-ai-authentication
source_filename: duckystocks-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://duckystocks.ai/en/developers/\ndocs: https://duckystocks.ai/en/developers/\nsee_also:\n- https://duckystocks.ai/skill.md\n- https://api.duckystocks.ai/.well-known/oauth-protected-resource\n- https://api.duckystocks.ai/.well-known/oauth-authorization-server\nnote: No OpenAPI is published; the surface is a remote Streamable HTTP MCP server. Profile read from the developer docs, skill.md and the two OAuth discovery documents (both GET 200 on 2026-12-24). No token, register or authorize endpoint was called.\nschemes:\n- name: none (keyless research profile)\n  type: none\n  applies_to: https://api.duckystocks.ai/mcp?profile=research\n  description: \"Public Research MCP (no login or API key for public disclosures)\"\n- name: oauth2\n  type: oauth2\n  version: OAuth 2.1\n  applies_to: https://api.duckystocks.ai/mcp\n  issuer: https://api.duckystocks.ai\n  authorization_endpoint: https://api.duckystocks.ai/oauth/authorize\n\
  \  token_endpoint: https://api.duckystocks.ai/oauth/token\n  registration_endpoint: https://api.duckystocks.ai/oauth/register\n  revocation_endpoint: https://api.duckystocks.ai/oauth/revoke\n  grant_types: [authorization_code, refresh_token]\n  pkce: S256\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  dynamic_client_registration: true\n  client_id_metadata_document_supported: true\n  bearer_methods: [header]\n  scopes: [read, write:watchlist, write:follows, write:holdings, write:alerts]\n  evidence: https://api.duckystocks.ai/.well-known/oauth-authorization-server\n- name: dk_live API key\n  type: apiKey\n  applies_to: https://api.duckystocks.ai/mcp\n  key_prefix: dk_live_\n  in: header\n  headers: [Authorization (Bearer), X-API-Key]\n  description: \"Signed-in members can create revocable dk_live_* API keys inside Ducky Signal Studio (Connect AI → API Key) ... then pass Authorization: Bearer dk_live_... or X-API-Key: dk_live_... to https://api.duckystocks.ai/mcp.\"\
  \n  evidence: https://duckystocks.ai/skill.md\n- name: website session\n  type: session\n  applies_to: https://api.duckystocks.ai (member HTTP routes /studio/*, /signal-playbooks*)\n  description: \"These member routes require an existing Ducky website session, supplied by its authenticated client. An MCP OAuth access token is scoped to /mcp; it is not a general HTTP API key.\"\n  evidence: https://duckystocks.ai/en/developers/\n"
source_yaml_url: https://artifacts.apis.io/duckystocks-ai/authentication/duckystocks-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Stock Market
- Financial Data
- Insider Trading
- SEC Filings
- 13F Holdings
- Investment Research
- MCP
---
