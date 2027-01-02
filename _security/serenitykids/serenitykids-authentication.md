---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Serenity Kids Authentication
name_suffix: Authentication
oauth_flows: []
overview: Serenity Kids declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Serenity Kids
provider_slug: serenitykids
scheme_count: 3
schemes:
- description: 'llms.txt section "Read-Only Browsing (No Authentication Required)": storefront product, collection and search JSON (GET /products/{handle}.json, GET /collections/{handle}/products.json) are readable without credentials.'
  name: anonymous-read
  type: none
- description: The UCP MCP endpoint (POST https://myserenitykids.com/api/ucp/mcp) carries no documented credential; the UCP OpenRPC schema requires a meta.ucp-agent.profile URI ("Platform agent identification. Maps to HTTP UCP-Agent header.") identifying the calling platform.
  name: ucp-agent-profile
  source: https://ucp.dev/2026-08-25/services/shopping/mcp.openrpc.json
  type: none
- description: '"Checkout requires human approval. Agents must not complete payment without explicit buyer consent." Payment is routed through buyer-approved Shop Pay flows.'
  name: buyer-approval
  type: human-in-the-loop
slug: serenitykids-authentication
source_filename: serenitykids-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://myserenitykids.com/llms.txt\ndocs: https://myserenitykids.com/llms.txt\nschemes:\n- name: anonymous-read\n  type: none\n  description: 'llms.txt section \"Read-Only Browsing (No Authentication Required)\": storefront product, collection and search JSON (GET /products/{handle}.json, GET /collections/{handle}/products.json) are readable without credentials.'\n- name: ucp-agent-profile\n  type: none\n  description: The UCP MCP endpoint (POST https://myserenitykids.com/api/ucp/mcp) carries no documented credential; the UCP OpenRPC schema requires a meta.ucp-agent.profile URI (\"Platform agent identification. Maps to HTTP UCP-Agent header.\") identifying the calling platform.\n  source: https://ucp.dev/2026-08-25/services/shopping/mcp.openrpc.json\n- name: buyer-approval\n  type: human-in-the-loop\n  description: '\"Checkout requires human approval. Agents must not complete payment without explicit buyer consent.\" Payment\
  \ is routed through buyer-approved Shop Pay flows.'\nnote: No OAuth, API keys or developer accounts are documented. The OpenID/OAuth protected-resource metadata observed at /.well-known/oauth-protected-resource is Shopify platform furniture and is not described in the store's docs.\n"
source_yaml_url: https://artifacts.apis.io/serenitykids/authentication/serenitykids-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Baby Food
- Consumer Packaged Goods
- Food and Beverage
- E-Commerce
- Organic
- Shopify
---
