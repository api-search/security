---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Juicy Marbles Authentication
name_suffix: Authentication
oauth_flows: []
overview: Juicy Marbles declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Juicy Marbles
provider_slug: juicy-marbles
scheme_count: 2
schemes:
- applies_to: server-to-server requests and hosted or remote browsers calling the store's UCP service
  evidence: Agents must identify their requests as agent-initiated. Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.
  name: Web Bot Auth (agent identification)
  type: http-message-signatures
- auth_url: https://accounts.shop.app
  evidence: 'UCP capability dev.ucp.common.identity_linking: providers.app.shop.accounts [{type: oauth2, auth_url: https://accounts.shop.app}], scopes {}'
  name: Shop account identity linking
  note: Optional buyer-account linking ("Connect their Shop account for personalized discovery and accelerated checkout with saved details"); the profile publishes no scopes.
  scopes: []
  source: https://juicymarbles.com/.well-known/ucp
  type: oauth2
slug: juicy-marbles-authentication
source_filename: juicy-marbles-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://juicymarbles.com/llms.txt\ndocs: https://juicymarbles.com/llms.txt\nname: Juicy Marbles authentication\nschemes:\n- name: Web Bot Auth (agent identification)\n  type: http-message-signatures\n  applies_to: server-to-server requests and hosted or remote browsers calling the store's UCP service\n  evidence: \"Agents must identify their requests as agent-initiated. Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.\"\n- name: Shop account identity linking\n  type: oauth2\n  auth_url: https://accounts.shop.app\n  scopes: []\n  source: https://juicymarbles.com/.well-known/ucp\n  evidence: \"UCP capability dev.ucp.common.identity_linking: providers.app.shop.accounts [{type: oauth2, auth_url: https://accounts.shop.app}], scopes {}\"\n  note: Optional buyer-account linking\
  \ (\"Connect their Shop account for personalized discovery and accelerated checkout with saved details\"); the profile publishes no scopes.\nanonymous_access: \"The MCP endpoint answered tools/list anonymously on 2026-12-17 (recorded in apis.yml by the discovery module); not re-called here.\"\nnote: Platform authentication is Shopify's; Juicy Marbles publishes no API keys or developer credentials.\n"
source_yaml_url: https://artifacts.apis.io/juicy-marbles/authentication/juicy-marbles-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Food
- Plant-Based Meat
- Consumer Packaged Goods
- E-Commerce
- Shopify
- Y Combinator
---
