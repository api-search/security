---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: UPPERVOID Authentication
name_suffix: Authentication
oauth_flows: []
overview: UPPERVOID declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: UPPERVOID
provider_slug: uppervoid
scheme_count: 1
schemes:
- applies_to: server-to-server requests and hosted or remote browsers acting as agents
  evidence: Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.
  name: web-bot-auth
  type: http-message-signatures
slug: uppervoid-authentication
source_filename: uppervoid-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.uppervoid.com/llms.txt\ndocs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\nnote: UPPERVOID publishes no developer API or OpenAPI. The only documented machine surface is the Shopify-hosted UCP/MCP storefront service advertised in its llms.txt/agents.md; that page names Web Bot Auth as the agent-identification requirement and defers to Shopify's documentation for the service's other authentication requirements. Buyer-account connection (Shop account) is described in Shopify's Shop skill, not by UPPERVOID.\nschemes:\n- name: web-bot-auth\n  type: http-message-signatures\n  applies_to: server-to-server requests and hosted or remote browsers acting as agents\n  evidence: \"Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.\"\n"
source_yaml_url: https://artifacts.apis.io/uppervoid/authentication/uppervoid-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Apparel
- Outdoor
- Mountaineering
- Trail Running
- E-Commerce
- Retail
---
