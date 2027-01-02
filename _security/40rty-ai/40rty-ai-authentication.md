---
anonymous_access: true
api_key_in: []
api_specs:
- filename: 40rty-ai-audit-api-openapi.yml
  format: yaml
  label: 40rty Audit API
  slug: 40rty-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/40rty-ai/openapi/40rty-ai-audit-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: 40rty Authentication
name_suffix: Authentication
oauth_flows: []
overview: 40rty declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: 40rty
provider_slug: 40rty-ai
scheme_count: 3
schemes:
- applies_to: AgentIQ Audit API (https://audit.40rty.ai/api/v1/*) and the audit + docs MCP servers (audit.40rty.ai/mcp, 40rty.ai/mcp)
  description: The API is public -- no API key, no account, no OAuth, no headers to set. It is rate limited by IP address instead.
  name: none
  type: none
- applies_to: AgentIQ for Shopify MCP server (https://mcp.40rty.ai/)
  authorization_url: https://mcp.40rty.ai/oauth/authorize
  client_id_metadata_document_supported: true
  description: The person authorizing must own a Shopify store with the AgentIQ app installed and an active subscription; the token reaches that store only.
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  metadata:
  - https://mcp.40rty.ai/.well-known/oauth-protected-resource
  - https://mcp.40rty.ai/.well-known/oauth-authorization-server
  name: agentiq-oauth
  pkce:
  - S256
  registration_url: https://mcp.40rty.ai/oauth/register
  scopes:
  - autopilot
  token_endpoint_auth_methods:
  - none
  token_url: https://mcp.40rty.ai/oauth/token
  type: oauth2
- applies_to: AMS platform via the forty CLI
  description: forty login stores an org API key in ~/.config/forty/credentials.json (revocable in the console); FORTY_API_KEY wins over login for CI.
  docs: https://docs.40rty.ai/reference/cli
  env_var: FORTY_API_KEY
  name: forty-cli-api-key
  type: apiKey
slug: 40rty-ai-authentication
source_filename: 40rty-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: 40rty authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://audit.40rty.ai/developers\ndocs: https://40rty.ai/auth.md\nschemes:\n- name: none\n  type: none\n  applies_to: AgentIQ Audit API (https://audit.40rty.ai/api/v1/*) and the audit + docs MCP servers (audit.40rty.ai/mcp, 40rty.ai/mcp)\n  description: The API is public -- no API key, no account, no OAuth, no headers to set. It is rate limited by IP address instead.\n- name: agentiq-oauth\n  type: oauth2\n  applies_to: AgentIQ for Shopify MCP server (https://mcp.40rty.ai/)\n  flows: [authorization_code, refresh_token]\n  pkce: [S256]\n  authorization_url: https://mcp.40rty.ai/oauth/authorize\n  token_url: https://mcp.40rty.ai/oauth/token\n  registration_url: https://mcp.40rty.ai/oauth/register\n  dynamic_client_registration: true\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [none]\n  scopes: [autopilot]\n  metadata:\n  - https://mcp.40rty.ai/.well-known/oauth-protected-resource\n\
  \  - https://mcp.40rty.ai/.well-known/oauth-authorization-server\n  description: The person authorizing must own a Shopify store with the AgentIQ app installed and an active subscription; the token reaches that store only.\n- name: forty-cli-api-key\n  type: apiKey\n  applies_to: AMS platform via the forty CLI\n  env_var: FORTY_API_KEY\n  description: forty login stores an org API key in ~/.config/forty/credentials.json (revocable in the console); FORTY_API_KEY wins over login for CI.\n  docs: https://docs.40rty.ai/reference/cli\n"
source_yaml_url: https://artifacts.apis.io/40rty-ai/authentication/40rty-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Agentic Commerce
- Shopify
- E-Commerce
- AI Agents
- MCP
- Answer Engine Optimization
- Product Catalog
---
