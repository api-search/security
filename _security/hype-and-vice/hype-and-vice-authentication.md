---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Hype and Vice Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hype and Vice declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Hype and Vice
provider_slug: hype-and-vice
scheme_count: 3
schemes:
- docs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth
  evidence: Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.
  name: web-bot-auth
  required_for: Server-to-server requests and hosted or remote browsers acting as agents
  type: http-message-signatures
- evidence: Place orders and submit payment only with the buyer's authorization. Follow required review and approval steps.
  name: buyer-authorization
  required_for: Completing checkout / submitting payment
  type: human-in-the-loop
- docs: https://shop.com/SKILL.md
  evidence: Connect their Shop account for personalized discovery and accelerated checkout with saved details.
  name: shop-account
  required_for: Personalized discovery and accelerated checkout (optional)
  type: optional-account-link
slug: hype-and-vice-authentication
source_filename: hype-and-vice-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://www.hypeandvice.com/agents.md\ndocs: https://www.hypeandvice.com/agents.md\nsummary: Hype and Vice publishes no developer API keys or OAuth flow. Its only programmatic surface is the Shopify-operated\n  UCP Shopping MCP service. The store's agents.md requires agents to identify their traffic, and says server-to-server and\n  remote-browser agents must use Web Bot Auth (Shopify's HTTP message-signature bot identification). No secret credential\n  is documented for catalog, cart or checkout tools. Placing an order needs the buyer's authorization on the checkout page.\nschemes:\n- name: web-bot-auth\n  type: http-message-signatures\n  required_for: Server-to-server requests and hosted or remote browsers acting as agents\n  evidence: \"Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication\
  \ requirements.\"\n  docs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\n- name: buyer-authorization\n  type: human-in-the-loop\n  required_for: Completing checkout / submitting payment\n  evidence: \"Place orders and submit payment only with the buyer's authorization. Follow required review and approval steps.\"\n- name: shop-account\n  type: optional-account-link\n  required_for: Personalized discovery and accelerated checkout (optional)\n  evidence: \"Connect their Shop account for personalized discovery and accelerated checkout with saved details.\"\n  docs: https://shop.com/SKILL.md\n"
source_yaml_url: https://artifacts.apis.io/hype-and-vice/authentication/hype-and-vice-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Apparel
- Fashion
- Sports
- Licensed Merchandise
- E-Commerce
- Retail
- College Sports
---
