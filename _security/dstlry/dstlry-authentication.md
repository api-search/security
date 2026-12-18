---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: DSTLRY Authentication
name_suffix: Authentication
oauth_flows: []
overview: DSTLRY declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: DSTLRY
provider_slug: dstlry
scheme_count: 2
schemes:
- applies_to: agent traffic to the store's UCP/MCP and storefront surfaces
  description: 'Verbatim from llms.txt: "Agents must identify their requests as agent-initiated. Server-to-server requests and hosted or remote browsers must use Web Bot Auth and follow the service''s authentication requirements. This helps the store recognize agent traffic and apply appropriate access and rate limits."'
  name: web-bot-auth
  type: http-message-signatures
- applies_to: buyer account linking
  description: The UCP profile advertises capability dev.ucp.common.identity_linking; the store publishes no further detail on the flow.
  evidence: https://dstlry.co/.well-known/ucp
  name: ucp-identity-linking
  type: oauth2
slug: dstlry-authentication
source_filename: dstlry-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://dstlry.co/llms.txt\ndocs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\nnote: DSTLRY has no developer API or auth docs of its own; its Shopify store's llms.txt states the agent-traffic requirement below. No endpoint was called to verify it.\nschemes:\n- name: web-bot-auth\n  type: http-message-signatures\n  applies_to: agent traffic to the store's UCP/MCP and storefront surfaces\n  description: 'Verbatim from llms.txt: \"Agents must identify their requests as agent-initiated. Server-to-server requests and hosted or remote browsers must use Web Bot Auth and follow the service''s authentication requirements. This helps the store recognize agent traffic and apply appropriate access and rate limits.\"'\n- name: ucp-identity-linking\n  type: oauth2\n  applies_to: buyer account linking\n  description: The UCP profile advertises capability dev.ucp.common.identity_linking; the store publishes no\
  \ further detail on the flow.\n  evidence: https://dstlry.co/.well-known/ucp\n"
source_yaml_url: https://artifacts.apis.io/dstlry/authentication/dstlry-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Comics
- Publishing
- Digital Collectibles
- Marketplace
- E-Commerce
- Creator Economy
---
