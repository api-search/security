---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SOSNA Gems Investments Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: SOSNA Gems Investments Inc. declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SOSNA Gems Investments Inc.
provider_slug: sosnagemsinvestmentsinc
scheme_count: 2
schemes:
- applies_to: agent-initiated server-to-server and hosted/remote browser requests to the storefront and UCP service
  name: web-bot-auth
  provider: Shopify platform feature, not SOSNA-authored
  quote: Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service's authentication requirements.
  type: http-message-signatures
- applies_to: placing orders and submitting payment
  name: buyer-authorization
  quote: Place orders and submit payment only with the buyer's authorization. Follow required review and approval steps.
  type: human-in-the-loop
slug: sosnagemsinvestmentsinc-authentication
source_filename: sosnagemsinvestmentsinc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://sosnagems.com/llms.txt\ndocs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\nsummary: SOSNA Gems publishes no developer API of its own. Its Shopify-hosted storefront advertises a UCP MCP endpoint\n  (https://sosnagems.com/api/ucp/mcp) in llms.txt; the only authentication guidance published is that agent traffic\n  must identify itself with Web Bot Auth, and that purchases need buyer authorization (optionally via a connected Shop account).\nschemes:\n- name: web-bot-auth\n  type: http-message-signatures\n  applies_to: agent-initiated server-to-server and hosted/remote browser requests to the storefront and UCP service\n  quote: Server-to-server requests and hosted or remote browsers must use [Web Bot Auth](https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth)\n    and follow the service's authentication requirements.\n  provider: Shopify platform feature, not SOSNA-authored\n\
  - name: buyer-authorization\n  type: human-in-the-loop\n  applies_to: placing orders and submitting payment\n  quote: Place orders and submit payment only with the buyer's authorization. Follow required review and approval steps.\n"
source_yaml_url: https://artifacts.apis.io/sosnagemsinvestmentsinc/authentication/sosnagemsinvestmentsinc-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Gemstones
- Diamonds
- Jewelry
- E-Commerce
- Investment
- Retail
---
