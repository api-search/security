---
anonymous_access: true
api_key_in: []
auth_types: []
description: Spindrift publishes no developer API of its own. The only programmatic surface is the Shopify-provided Universal Commerce Protocol (UCP) shopping MCP on its Spindrift Market store. Discovery (GET /.well-known/ucp) and MCP tools/list answered anonymously (HTTP 200, 2026-12-24); the store's llms.txt requires agent traffic to identify itself with Shopify Web Bot Auth and requires buyer authorization before orders are placed.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Spindrift Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spindrift declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Spindrift
provider_slug: spindriftbeverage
scheme_count: 4
schemes:
- applies_to: UCP discovery profile and MCP tools/list at https://drinkspindrift.com/api/ucp/mcp
  evidence: Anonymous JSON-RPC tools/list returned HTTP 200 with 14 tools (examples/spindriftbeverage-ucp-mcp-tools-list.json).
  name: anonymous
  type: none
- applies_to: agent-initiated server-to-server and hosted/remote-browser traffic
  docs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth
  evidence: Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.
  name: web-bot-auth
  type: http-message-signatures
- applies_to: every UCP MCP tool call (meta.ucp-agent.profile is a required input)
  evidence: tool inputSchema meta.ucp-agent.profile, "Agent profile URI for UCP discovery."
  name: ucp-agent-profile
  type: agent-profile-uri
- applies_to: complete_checkout / order placement
  evidence: Place orders and submit payment only with the buyer's authorization. Follow required review and approval steps.
  name: buyer-authorization
  type: human-in-the-loop
slug: spindriftbeverage-authentication
source_filename: spindriftbeverage-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Spindrift authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://drinkspindrift.com/llms.txt\ndocs: https://drinkspindrift.com/llms.txt\ndescription: Spindrift publishes no developer API of its own. The only programmatic surface is the Shopify-provided\n  Universal Commerce Protocol (UCP) shopping MCP on its Spindrift Market store. Discovery (GET /.well-known/ucp) and\n  MCP tools/list answered anonymously (HTTP 200, 2026-12-24); the store's llms.txt requires agent traffic to identify\n  itself with Shopify Web Bot Auth and requires buyer authorization before orders are placed.\nschemes:\n- name: anonymous\n  type: none\n  applies_to: UCP discovery profile and MCP tools/list at https://drinkspindrift.com/api/ucp/mcp\n  evidence: Anonymous JSON-RPC tools/list returned HTTP 200 with 14 tools (examples/spindriftbeverage-ucp-mcp-tools-list.json).\n- name: web-bot-auth\n  type: http-message-signatures\n  applies_to: agent-initiated server-to-server and\
  \ hosted/remote-browser traffic\n  evidence: \"Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.\"\n  docs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\n- name: ucp-agent-profile\n  type: agent-profile-uri\n  applies_to: every UCP MCP tool call (meta.ucp-agent.profile is a required input)\n  evidence: tool inputSchema meta.ucp-agent.profile, \"Agent profile URI for UCP discovery.\"\n- name: buyer-authorization\n  type: human-in-the-loop\n  applies_to: complete_checkout / order placement\n  evidence: \"Place orders and submit payment only with the buyer's authorization. Follow required review and approval steps.\"\nnote: Shop account connection (Shop skill, https://shop.com/SKILL.md) is offered for personalized discovery and accelerated checkout; it is Shopify's mechanism, not a Spindrift credential.\n"
source_yaml_url: https://artifacts.apis.io/spindriftbeverage/authentication/spindriftbeverage-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Beverages
- Sparkling Water
- Consumer Goods
- Food and Beverage
- E-Commerce
---
