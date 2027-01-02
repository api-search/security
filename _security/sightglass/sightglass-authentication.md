---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sightglass Coffee Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sightglass Coffee declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sightglass Coffee
provider_slug: sightglass
scheme_count: 2
schemes:
- applies_to: server-to-server requests and hosted or remote browser agents calling the UCP / MCP service
  evidence: Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.
  name: Web Bot Auth
  type: http-message-signatures
- applies_to: personalized discovery and accelerated checkout via the Shop skill
  evidence: Connect their Shop account for personalized discovery and accelerated checkout with saved details.
  name: Shop account connection
  type: delegated-buyer-account
slug: sightglass-authentication
source_filename: sightglass-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://sightglasscoffee.com/llms.txt\ndocs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\nname: Sightglass Coffee authentication\nnote: Sightglass publishes no first-party developer API. Its only agent surface is the Shopify-hosted UCP\n  storefront service (MCP endpoint https://sightglasscoffee.com/api/ucp/mcp). Its llms.txt states the\n  authentication expectations quoted below; no OpenAPI securitySchemes exist to derive from.\nschemes:\n- name: Web Bot Auth\n  type: http-message-signatures\n  applies_to: server-to-server requests and hosted or remote browser agents calling the UCP / MCP service\n  evidence: \"Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.\"\n- name: Shop account connection\n  type: delegated-buyer-account\n  applies_to:\
  \ personalized discovery and accelerated checkout via the Shop skill\n  evidence: \"Connect their Shop account for personalized discovery and accelerated checkout with saved details.\"\nbuyer_authorization:\n  evidence: \"Place orders and submit payment only with the buyer's authorization. Follow required review and approval steps.\"\n"
source_yaml_url: https://artifacts.apis.io/sightglass/authentication/sightglass-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Coffee
- Specialty Coffee
- Coffee Roaster
- Food and Beverage
- E-Commerce
- Subscription
- Wholesale
---
