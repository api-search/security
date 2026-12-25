---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Zen Beverage Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zen Beverage declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Zen Beverage
provider_slug: zenbeverage
scheme_count: 2
schemes:
- applies_to: https://zenwtr.com/api/ucp/mcp
  evidence: Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.
  name: Web Bot Auth
  type: http-message-signatures
- applies_to: checkout
  evidence: Connect their Shop account for personalized discovery and accelerated checkout with saved details.
  name: Shop account (buyer)
  type: user-account
slug: zenbeverage-authentication
source_filename: zenbeverage-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Zen Beverage authentication\ngenerated: '2026-12-22'\nmethod: searched\nsource: https://zenwtr.com/llms.txt\ndocs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\nnote: Zen Beverage publishes no API of its own. The only documented machine surface is the Shopify-operated UCP / MCP\n  storefront endpoint advertised in its llms.txt; that file states agents must identify themselves with Web Bot Auth\n  and that purchases require buyer authorization (Shop account / Shop Pay). No securitySchemes exist because no OpenAPI\n  is held.\nschemes:\n- name: Web Bot Auth\n  type: http-message-signatures\n  applies_to: https://zenwtr.com/api/ucp/mcp\n  evidence: Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth)\n    and follow the service's authentication requirements.\n- name: Shop account (buyer)\n  type: user-account\n  applies_to: checkout\n  evidence:\
  \ Connect their Shop account for personalized discovery and accelerated checkout with saved details.\n"
source_yaml_url: https://artifacts.apis.io/zenbeverage/authentication/zenbeverage-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Beverages
- Bottled Water
- Consumer Goods
- Sustainability
- E-Commerce
---
