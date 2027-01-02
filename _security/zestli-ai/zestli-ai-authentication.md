---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Zestli Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zestli declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Zestli
provider_slug: zestli-ai
scheme_count: 2
schemes:
- applies_to: https://api.zestli.ai/commerce/mcp
  authorization_server: https://api.zestli.ai/commerce
  bearer_methods:
  - header
  evidence: 'OAuth protected-resource metadata (RFC 9728) served at https://api.zestli.ai/.well-known/oauth-protected-resource: authorization_servers, bearer_methods_supported [header], pkce_required true.'
  flow: authorizationCode
  name: Zestli OAuth account linking
  pkce_required: true
  scopes:
  - commerce:search
  - commerce:manage
  - commerce:book
  - commerce:account
  - commerce:business
  - commerce:creator
  type: oauth2
- evidence: 'llms.txt: "Public search, offer details and availability need no account."'
  name: Public tools
  tools:
  - check_availability
  - get_supply_details
  - search_supply
  type: none
slug: zestli-ai-authentication
source_filename: zestli-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api.zestli.ai/.well-known/oauth-protected-resource\ndocs: https://zestli.ai/assistant-permissions\nschemes:\n- type: oauth2\n  name: Zestli OAuth account linking\n  flow: authorizationCode\n  pkce_required: true\n  authorization_server: https://api.zestli.ai/commerce\n  bearer_methods:\n  - header\n  scopes:\n  - commerce:search\n  - commerce:manage\n  - commerce:book\n  - commerce:account\n  - commerce:business\n  - commerce:creator\n  applies_to: https://api.zestli.ai/commerce/mcp\n  evidence: 'OAuth protected-resource metadata (RFC 9728) served at https://api.zestli.ai/.well-known/oauth-protected-resource:\n    authorization_servers, bearer_methods_supported [header], pkce_required true.'\n- type: none\n  name: Public tools\n  tools:\n  - check_availability\n  - get_supply_details\n  - search_supply\n  evidence: 'llms.txt: \"Public search, offer details and availability need no account.\"'\nnotes:\n- Protected actions\
  \ require a linked account (OAuth) and the relevant permissions; the payer approves every purchase\n  (llms.txt).\n- Authorization-server endpoints were not called (probe-safety rule); only the protected-resource metadata was read.\n"
source_yaml_url: https://artifacts.apis.io/zestli-ai/authentication/zestli-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Travel
- Booking
- Hospitality
- Tours and Activities
- MCP
- AI Agents
- Commerce
---
