---
anonymous_access: false
api_key_in: []
api_specs:
- filename: loopthink-ai-openapi-generated.yml
  format: yaml
  label: Loopthink API
  slug: loopthink-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopthink-ai/openapi/_ae-authored/loopthink-ai-openapi-generated.yml
auth_types: []
description: Authentication schemes described for Loopthink’s hosted OAuth proxy and n8n’s built‑in OAuth2 option.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Loopthink Authentication
name_suffix: Authentication
oauth_flows: []
overview: Loopthink declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Loopthink
provider_slug: loopthink-ai
scheme_count: 2
schemes:
- evidence: This is our product. Paste the trigger's production URL and its bearer token into Loopthink, choose which of the workflow's tools are exposed and who may call them, then install the connector URL in Claude.
  how_to_obtain: Via the Loopthink product UI where you configure the connector URL and bearer token.
  name: Loopthink hosted OAuth proxy
  type: oauth2
- evidence: Set Authentication to n8n User Auth (OAuth2).
  how_to_obtain: Enabled in n8n by selecting the n8n User Auth (OAuth2) option on the MCP Server Trigger node.
  name: n8n User Auth (OAuth2)
  type: oauth2
slug: loopthink-ai-authentication
source_filename: loopthink-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.loopthink.ai/blog/mcp-oauth-proxy-compared
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.loopthink.ai/blog/mcp-oauth-proxy-compared\nsources:\n- https://www.loopthink.ai/blog/mcp-oauth-proxy-compared\n- https://www.loopthink.ai/blog/mcp-authentication-claude-ai\n- https://www.loopthink.ai/blog/n8n-claude-connector-setup\ndescription: Authentication schemes described for Loopthink’s hosted OAuth proxy and n8n’s built‑in OAuth2 option.\nschemes:\n- type: oauth2\n  name: Loopthink hosted OAuth proxy\n  evidence: This is our product. Paste the trigger's production URL and its bearer token into Loopthink, choose which of the workflow's tools\n    are exposed and who may call them, then install the connector URL in Claude.\n  how_to_obtain: Via the Loopthink product UI where you configure the connector URL and bearer token.\n- type: oauth2\n  name: n8n User Auth (OAuth2)\n  evidence: Set Authentication to n8n User Auth (OAuth2).\n  how_to_obtain: Enabled in n8n\
  \ by selecting the n8n User Auth (OAuth2) option on the MCP Server Trigger node.\ndocs: https://www.loopthink.ai/blog/mcp-oauth-proxy-compared\n"
source_yaml_url: https://artifacts.apis.io/loopthink-ai/authentication/loopthink-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Gateways
- Integration
- EU-hosted
- Software-as-a-Service
---
