---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zouk Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zouk declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Zouk
provider_slug: zouk2
scheme_count: 2
schemes:
- applies_to: https://zoukbags.myshopify.com/api/ucp/mcp
  evidence: Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.
  name: web-bot-auth
  source: https://zouk.co.in/llms.txt
  type: agent-identification
- applies_to: https://zoukbags.myshopify.com/api/ucp/mcp
  evidence: MCP tools/list returned 16 tools without credentials on 2026-12-01.
  name: anonymous-discovery
  source: examples/zouk2-ucp-mcp-tools-list.json
  type: none
slug: zouk2-authentication
source_filename: zouk2-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: searched\nsource: https://zouk.co.in/llms.txt\ndocs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\nsummary: Zouk publishes no API of its own and no OpenAPI. Its only machine surface is the Shopify-hosted UCP MCP endpoint advertised in its llms.txt and /.well-known/ucp. The llms.txt requires agents to identify their traffic (Web Bot Auth for server-to-server and remote-browser requests) and to follow \"the service's authentication requirements\"; an anonymous tools/list against the endpoint succeeded on 2026-12-01 (examples/zouk2-ucp-mcp-tools-list.json). Buyer-personalised checkout is via connecting a Shop account (Shop skill), documented by Shopify, not Zouk.\nschemes:\n- name: web-bot-auth\n  type: agent-identification\n  applies_to: https://zoukbags.myshopify.com/api/ucp/mcp\n  evidence: \"Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth)\
  \ and follow the service's authentication requirements.\"\n  source: https://zouk.co.in/llms.txt\n- name: anonymous-discovery\n  type: none\n  applies_to: https://zoukbags.myshopify.com/api/ucp/mcp\n  evidence: MCP tools/list returned 16 tools without credentials on 2026-12-01.\n  source: examples/zouk2-ucp-mcp-tools-list.json\n"
source_yaml_url: https://artifacts.apis.io/zouk2/authentication/zouk2-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fashion
- E-Commerce
- Retail
- Lifestyle
- Direct to Consumer
- India
---
