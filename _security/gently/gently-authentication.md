---
anonymous_access: false
api_key_in: []
auth_types:
- web-bot-auth
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Gently Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gently secures its APIs with web-bot-auth across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Gently
provider_slug: gently
scheme_count: 1
schemes:
- applies_to: UCP MCP endpoint https://gently.co.id/api/ucp/mcp and agent browsing of the storefront
  description: 'llms.txt: "Agents must identify their requests as agent-initiated. Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service''s authentication requirements."'
  name: webBotAuth
  type: http-message-signatures
slug: gently-authentication
source_filename: gently-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://gently.co.id/llms.txt\ndocs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\nsummary:\n  types:\n  - web-bot-auth\nnote: No OpenAPI or developer docs are published. The only documented requirement is agent identification, set out in the Shopify-generated llms.txt.\nschemes:\n- name: webBotAuth\n  type: http-message-signatures\n  description: 'llms.txt: \"Agents must identify their requests as agent-initiated. Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service''s authentication requirements.\"'\n  applies_to: UCP MCP endpoint https://gently.co.id/api/ucp/mcp and agent browsing of the storefront\n"
source_yaml_url: https://artifacts.apis.io/gently/authentication/gently-authentication.yml
summary_line: web-bot-auth · 1 scheme
tags:
- Company
- Baby Care
- Personal Care
- Consumer Goods
- E-Commerce
- Indonesia
---
