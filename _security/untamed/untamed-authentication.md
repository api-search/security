---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Untamed Authentication
name_suffix: Authentication
oauth_flows: []
overview: Untamed declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Untamed
provider_slug: untamed
scheme_count: 3
schemes:
- description: 'Agent identification, not account login. The store says: "Server-to-server requests and hosted or remote browsers must use Web Bot Auth and follow the service''s authentication requirements."'
  evidence: https://untamed.com/llms.txt
  name: web-bot-auth
  type: http-message-signatures
- description: Every UCP MCP tool input schema requires meta.ucp-agent.profile, an agent profile URI used for UCP discovery (from the anonymous tools/list saved in json-schema/untamed-ucp-mcp-tools-list.json).
  evidence: json-schema/untamed-ucp-mcp-tools-list.json
  name: ucp-agent-profile
  type: request-metadata
- authorization_server: https://shopify.com/authentication/43504664732
  description: Per the apis.yml record, the store's OAuth protected-resource document names the authorization server https://shopify.com/authentication/43504664732 (Shopify customer accounts). That document was not re-fetched in this pass; untamed.com returned a Cloudflare challenge (403) to plain requests on 2026-12-24.
  name: shopify-oauth
  type: oauth2
slug: untamed-authentication
source_filename: untamed-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://untamed.com/llms.txt\ndocs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\nschemes:\n- name: web-bot-auth\n  type: http-message-signatures\n  description: 'Agent identification, not account login. The store says: \"Server-to-server requests and hosted or remote browsers must use Web Bot Auth and follow the service''s authentication requirements.\"'\n  evidence: https://untamed.com/llms.txt\n- name: ucp-agent-profile\n  type: request-metadata\n  description: Every UCP MCP tool input schema requires meta.ucp-agent.profile, an agent profile URI used for UCP discovery (from the anonymous tools/list saved in json-schema/untamed-ucp-mcp-tools-list.json).\n  evidence: json-schema/untamed-ucp-mcp-tools-list.json\n- name: shopify-oauth\n  type: oauth2\n  description: Per the apis.yml record, the store's OAuth protected-resource document names the authorization server https://shopify.com/authentication/43504664732\
  \ (Shopify customer accounts). That document was not re-fetched in this pass; untamed.com returned a Cloudflare challenge (403) to plain requests on 2026-12-24.\n  authorization_server: https://shopify.com/authentication/43504664732\nanonymous_access: tools/list on https://untamed.com/api/ucp/mcp answered anonymously (recorded in json-schema/). Buyer-authorized purchase steps hand off to the checkout page.\n"
source_yaml_url: https://artifacts.apis.io/untamed/authentication/untamed-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Pet Food
- Cat Food
- Subscription
- Direct to Consumer
- E-Commerce
- B Corp
- United Kingdom
---
