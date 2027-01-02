---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: twoplus Fertility Authentication
name_suffix: Authentication
oauth_flows: []
overview: twoplus Fertility declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: twoplus Fertility
provider_slug: twoplus-fertility
scheme_count: 3
schemes:
- applies_to: UCP MCP initialize / tools/list and catalog tools
  evidence: https://twoplusfertility.com/api/ucp/mcp
  name: anonymous
  type: none
- authorization_servers:
  - https://shopify.com/authentication/60743614710
  bearer_methods_supported:
  - header
  evidence: https://twoplusfertility.com/.well-known/oauth-protected-resource
  name: shopify-customer-oauth
  resource: https://twoplusfertility.com
  type: oauth2
- evidence: https://twoplusfertility.com/llms.txt
  name: web-bot-auth
  note: 'llms.txt: "Server-to-server requests and hosted or remote browsers must use Web Bot Auth and follow the service''s authentication requirements."'
  type: http-message-signatures
slug: twoplus-fertility-authentication
source_filename: twoplus-fertility-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://twoplusfertility.com/.well-known/oauth-protected-resource (HTTP 200) and anonymous MCP tools/list\n  at https://twoplusfertility.com/api/ucp/mcp (HTTP 200)\nsummary: No published OpenAPI. The storefront UCP MCP endpoint answers initialize and tools/list without credentials.\n  The store publishes an OAuth 2.0 protected-resource document (RFC 9728) naming Shopify authentication as its authorization\n  server, with bearer tokens in the Authorization header, used for buyer identity. The llms.txt asks server-to-server\n  agents to identify themselves with Web Bot Auth.\ndocs: https://twoplusfertility.com/llms.txt\nschemes:\n- name: anonymous\n  type: none\n  applies_to: UCP MCP initialize / tools/list and catalog tools\n  evidence: https://twoplusfertility.com/api/ucp/mcp\n- name: shopify-customer-oauth\n  type: oauth2\n  bearer_methods_supported:\n  - header\n  authorization_servers:\n  - https://shopify.com/authentication/60743614710\n\
  \  resource: https://twoplusfertility.com\n  evidence: https://twoplusfertility.com/.well-known/oauth-protected-resource\n- name: web-bot-auth\n  type: http-message-signatures\n  note: 'llms.txt: \"Server-to-server requests and hosted or remote browsers must use Web Bot Auth and follow the\n    service''s authentication requirements.\"'\n  evidence: https://twoplusfertility.com/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/twoplus-fertility/authentication/twoplus-fertility-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Fertility
- Healthcare
- E-Commerce
- Consumer Health
- MCP
- Universal Commerce Protocol
- Singapore
---
