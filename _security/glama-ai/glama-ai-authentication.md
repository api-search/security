---
anonymous_access: false
api_key_in: []
api_specs:
- filename: glama-ai-openapi-generated.yml
  format: yaml
  label: Glama API
  slug: glama-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glama-ai/openapi/_ae-authored/glama-ai-openapi-generated.yml
auth_types: []
description: Glama MCP Gateway injects credentials into client requests. Clients authenticate using either OAuth 2.0 tokens managed by the gateway or a workspace API key used as a bearer token.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Glama Authentication
name_suffix: Authentication
oauth_flows: []
overview: Glama declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Glama
provider_slug: glama-ai
scheme_count: 2
schemes:
- evidence: Sign in with OAuth, or use a workspace API key as a bearer token.
  header: Authorization
  how_to_obtain: Obtained via OAuth flow managed by the Glama Gateway or generated as a workspace API key.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: Injects credentials – OAuth tokens and API keys stored once, refreshed automatically.
  header: Authorization
  how_to_obtain: OAuth tokens are stored and refreshed automatically by the Glama Gateway.
  location: header
  name: OAuth 2.0
  type: oauth2
slug: glama-ai-authentication
source_filename: glama-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://glama.ai/mcp/faq#faq-list-authenticated-mcp-connector
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://glama.ai/mcp/faq#faq-list-authenticated-mcp-connector\nsources:\n- https://glama.ai/mcp/faq#faq-list-authenticated-mcp-connector\n- https://glama.ai/mcp/connectors?attributes=auth%3Aoauth2\n- https://glama.ai/mcp/connectors?attributes=oauth%3Ahosted\n- https://glama.ai/mcp/clients?attributes=feature%3Aoauth_client_credentials\ndescription: Glama MCP Gateway injects credentials into client requests. Clients authenticate using either OAuth 2.0 tokens managed by the gateway\n  or a workspace API key used as a bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Sign in with OAuth, or use a workspace API key as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtained via OAuth flow managed by the Glama Gateway or generated as a workspace API key.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: Injects credentials – OAuth\
  \ tokens and API keys stored once, refreshed automatically.\n  location: header\n  header: Authorization\n  how_to_obtain: OAuth tokens are stored and refreshed automatically by the Glama Gateway.\ndocs: https://glama.ai/mcp/faq#faq-list-authenticated-mcp-connector\n"
source_yaml_url: https://artifacts.apis.io/glama-ai/authentication/glama-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- MCP
- LLM Gateway
- MCP Gateway
- MCP Marketplace
- AI Workspace
- Multi-Provider
- OAuth
- Observability
- Authentication
---
