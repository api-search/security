---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: The Pro's Closet Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Pro's Closet declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: The Pro's Closet
provider_slug: the-pro-s-closet-tpc
scheme_count: 3
schemes:
- description: 'llms.txt: "Agents must identify their requests as agent-initiated. Server-to-server requests and hosted or remote browsers must use Web Bot Auth and follow the service''s authentication requirements."'
  docs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth
  name: web-bot-auth
  type: agent-identification
- description: Every MCP tool input carries meta.ucp-agent.profile (required), the "Agent profile URI for UCP discovery."
  name: ucp-agent-profile
  source: examples/the-pro-s-closet-tpc-ucp-mcp-tools-list.json
  type: agent-profile
- description: The UCP profile advertises the dev.ucp.common.identity_linking capability (buyer account linking, e.g. a connected Shop account per llms.txt). Details are not documented by the store.
  name: ucp-identity-linking
  source: https://www.theproscloset.com/.well-known/ucp
  type: identity-linking
slug: the-pro-s-closet-tpc-authentication
source_filename: the-pro-s-closet-tpc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.theproscloset.com/llms.txt\ndocs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\nnote: The company publishes no REST API and no securitySchemes. Its only programmatic surface is the Shopify-hosted UCP MCP endpoint advertised in llms.txt and /.well-known/ucp. An anonymous tools/list returned 16 tools on 2026-12-24 (recorded by another module in examples/the-pro-s-closet-tpc-ucp-mcp-tools-list.json). Login/token endpoints were not called.\nschemes:\n- name: web-bot-auth\n  type: agent-identification\n  description: 'llms.txt: \"Agents must identify their requests as agent-initiated. Server-to-server requests and hosted or remote browsers must use Web Bot Auth and follow the service''s authentication requirements.\"'\n  docs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\n- name: ucp-agent-profile\n  type: agent-profile\n  description: Every MCP tool input carries\
  \ meta.ucp-agent.profile (required), the \"Agent profile URI for UCP discovery.\"\n  source: examples/the-pro-s-closet-tpc-ucp-mcp-tools-list.json\n- name: ucp-identity-linking\n  type: identity-linking\n  description: The UCP profile advertises the dev.ucp.common.identity_linking capability (buyer account linking, e.g. a connected Shop account per llms.txt). Details are not documented by the store.\n  source: https://www.theproscloset.com/.well-known/ucp\n"
source_yaml_url: https://artifacts.apis.io/the-pro-s-closet-tpc/authentication/the-pro-s-closet-tpc-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Bicycles
- E-Commerce
- Retail
- Pre-Owned
- Cycling
- Recommerce
---
