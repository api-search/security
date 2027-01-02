---
anonymous_access: true
api_key_in: []
api_specs:
- filename: getissuer-ai-events-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Events API
  slug: getissuer-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-events-api-openapi.yml
- filename: getissuer-ai-facts-json-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Facts.json API
  slug: getissuer-ai-facts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-facts-json-api-openapi.yml
- filename: getissuer-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Llms.txt API
  slug: getissuer-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-llms-txt-api-openapi.yml
- filename: getissuer-ai-mcp-api-openapi.yml
  format: yaml
  label: Allooloo Issuer MCP API
  slug: getissuer-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-mcp-api-openapi.yml
- filename: getissuer-ai-nodes-json-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Nodes.json API
  slug: getissuer-ai-nodes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-nodes-json-api-openapi.yml
- filename: getissuer-ai-record-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Record API
  slug: getissuer-ai-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-record-api-openapi.yml
- filename: getissuer-ai-well-known-api-openapi.yml
  format: yaml
  label: Allooloo Issuer .well Known API
  slug: getissuer-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-well-known-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Allooloo Issuer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Allooloo Issuer declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Allooloo Issuer
provider_slug: getissuer-ai
scheme_count: 2
schemes:
- applies_to: every MCP, record and event path
  evidence: '"Public routes — every surface, every MCP, every record and event path — answer without a token, read-only, public-record only."'
  name: public
  type: none
- applies_to: licensed routes
  authorization_server: https://agentic-registries.ai
  bearer_methods:
  - header
  flows:
  - client_credentials
  metadata: https://agentic-registries.ai/.well-known/oauth-authorization-server
  name: registries-oauth2
  protected_resource_metadata: https://getissuer.ai/.well-known/oauth-protected-resource
  registration: RFC 7591 dynamic client registration, or anonymous agent identity registration
  scopes:
  - records:read
  - events:read
  - licensed:read
  type: oauth2
slug: getissuer-ai-authentication
source_filename: getissuer-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://getissuer.ai/auth.md ; https://getissuer.ai/.well-known/oauth-protected-resource ; https://getissuer.ai/docs\ndocs: https://getissuer.ai/auth.md\nsummary: Public routes (every MCP, record and event path) require no authentication. Licensed routes take an OAuth 2.0 bearer token (header) issued by the Registries authorization server https://agentic-registries.ai via client_credentials after RFC 7591 dynamic registration or anonymous agent registration.\nschemes:\n- name: public\n  type: none\n  applies_to: every MCP, record and event path\n  evidence: '\"Public routes — every surface, every MCP, every record and event path — answer without a token, read-only, public-record only.\"'\n- name: registries-oauth2\n  type: oauth2\n  flows:\n  - client_credentials\n  authorization_server: https://agentic-registries.ai\n  metadata: https://agentic-registries.ai/.well-known/oauth-authorization-server\n  registration: RFC 7591\
  \ dynamic client registration, or anonymous agent identity registration\n  bearer_methods:\n  - header\n  scopes:\n  - records:read\n  - events:read\n  - licensed:read\n  applies_to: licensed routes\n  protected_resource_metadata: https://getissuer.ai/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/getissuer-ai/authentication/getissuer-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Capital Markets
- Financial Data
- MCP
- AI Agents
- Issuer Data
- x402
- Know Your Product
---
