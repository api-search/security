---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sauz Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sauz declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sauz
provider_slug: sauz
scheme_count: 1
schemes:
- applies_to: server-to-server and hosted/remote-browser agent requests
  evidence: Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.
  name: web-bot-auth
  type: http-message-signatures
slug: sauz-authentication
source_filename: sauz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://getsauz.com/llms.txt\ndocs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\nscope: Sauz Storefront UCP MCP Server (https://getsauz.com/api/ucp/mcp), a Shopify platform surface; Sauz publishes no API of its own.\nschemes:\n- name: web-bot-auth\n  type: http-message-signatures\n  applies_to: server-to-server and hosted/remote-browser agent requests\n  evidence: \"Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.\"\nsummary: The storefront llms.txt requires agents to identify agent-initiated traffic with Web Bot Auth; no API keys, OAuth scopes or developer credentials are published by Sauz.\n"
source_yaml_url: https://artifacts.apis.io/sauz/authentication/sauz-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Food and Beverage
- Consumer Packaged Goods
- Pasta Sauce
- E-Commerce
- Direct to Consumer
- Wholesale
---
