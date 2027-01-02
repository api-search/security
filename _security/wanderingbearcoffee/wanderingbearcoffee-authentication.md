---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Wandering Bear Coffee Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wandering Bear Coffee declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Wandering Bear Coffee
provider_slug: wanderingbearcoffee
scheme_count: 2
schemes:
- description: Agents must identify their requests as agent-initiated. Server-to-server requests and hosted or remote browsers must use Web Bot Auth and follow the service's authentication requirements.
  name: web-bot-auth
  type: http-message-signatures
- description: Place orders and submit payment only with the buyer's authorization. Follow required review and approval steps.
  name: buyer-authorization
  type: user-handoff
slug: wanderingbearcoffee-authentication
source_filename: wanderingbearcoffee-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Wandering Bear Coffee authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://wanderingbearcoffee.com/llms.txt\ndocs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\nnote: No OpenAPI is published. The UCP MCP service requires agent identification rather than API keys; buyer-authorized actions (checkout completion) use Shop account / Shop Pay hand-offs per llms.txt.\nschemes:\n- name: web-bot-auth\n  type: http-message-signatures\n  description: \"Agents must identify their requests as agent-initiated. Server-to-server requests and hosted or remote browsers must use Web Bot Auth and follow the service's authentication requirements.\"\n- name: buyer-authorization\n  type: user-handoff\n  description: \"Place orders and submit payment only with the buyer's authorization. Follow required review and approval steps.\"\n"
source_yaml_url: https://artifacts.apis.io/wanderingbearcoffee/authentication/wanderingbearcoffee-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Coffee
- Cold Brew
- Beverages
- Consumer Packaged Goods
- E-Commerce
- Subscription
---
