---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Kexlo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kexlo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Kexlo
provider_slug: kexlo-io
scheme_count: 3
schemes:
- applies_to: https://kexlo.io/api/public/mcp
  description: 'Kexlo Shipping Quotes MCP server. Docs: "Authentication: None: no account, no key, no sign-in". Requests are rate limited per network instead.'
  name: public-no-auth
  type: none
- applies_to: https://app.kexlo.io/api/mcp/connect
  description: 'Kexlo client-account MCP connector. Docs: "Sign in with your Kexlo account (OAuth 2.0). No key to copy". The account owner chooses what the assistant may change (orders, products and stock, settings); reading is always part of a connection. Kexlo stores only hashes of the sign-in tokens; an unused connection ends after 90 days.'
  flows: not documented (authorization/token URLs are not published in the docs; not probed per probe-safety rules)
  name: client-oauth2
  type: oauth2
- applies_to: https://app.kexlo.io/api/mcp/connect
  description: 'Docs: "Other AI assistants can connect a client account with a key made in the dashboard" and "Each key carries only the permissions you give it and can be revoked at any time." Header name / location not published.'
  name: client-dashboard-key
  source: https://kexlo.io/integrations.md
  type: apiKey
slug: kexlo-io-authentication
source_filename: kexlo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Kexlo authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://kexlo.io/ai-assistants.md\ndocs: https://kexlo.io/ai-assistants\nschemes:\n- name: public-no-auth\n  type: none\n  applies_to: https://kexlo.io/api/public/mcp\n  description: 'Kexlo Shipping Quotes MCP server. Docs: \"Authentication: None: no account, no key, no sign-in\". Requests are rate limited per network instead.'\n- name: client-oauth2\n  type: oauth2\n  applies_to: https://app.kexlo.io/api/mcp/connect\n  description: 'Kexlo client-account MCP connector. Docs: \"Sign in with your Kexlo account (OAuth 2.0). No key to copy\". The account owner chooses what the assistant may change (orders, products and stock, settings); reading is always part of a connection. Kexlo stores only hashes of the sign-in tokens; an unused connection ends after 90 days.'\n  flows: not documented (authorization/token URLs are not published in the docs; not probed per probe-safety rules)\n- name: client-dashboard-key\n\
  \  type: apiKey\n  applies_to: https://app.kexlo.io/api/mcp/connect\n  description: 'Docs: \"Other AI assistants can connect a client account with a key made in the dashboard\" and \"Each key carries only the permissions you give it and can be revoked at any time.\" Header name / location not published.'\n  source: https://kexlo.io/integrations.md\n"
source_yaml_url: https://artifacts.apis.io/kexlo-io/authentication/kexlo-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Shipping
- Fulfillment
- Sourcing
- Logistics
- E-Commerce
- DDP
- China
- MCP
---
