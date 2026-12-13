---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Supp Authentication
name_suffix: Authentication
oauth_flows: []
overview: Supp declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Supp
provider_slug: supp-support
scheme_count: 4
schemes:
- header: X-API-Key
  in: header
  key_prefix: pk_live_
  name: publishableKey
  type: apiKey
  use: Widget and public endpoints (widget endpoints also accept api_key in the JSON body / query)
- header: X-API-Key
  in: header
  key_prefix: sk_live_
  name: secretKey
  type: apiKey
  use: Server-side and admin endpoints
- bearerFormat: JWT
  name: bearerJwt
  scheme: bearer
  type: http
  use: Dashboard and authenticated endpoints
- docs: https://github.com/supp-support/docs/blob/main/integrations.md
  name: integrationOAuth
  type: oauth2-outbound
  use: Supp connects to third-party tools (GitHub, Linear, Jira, Notion, Slack, Intercom) via OAuth; POST /api/integrations/connect returns the OAuth URL. This is Supp acting as an OAuth client, not an OAuth server for Supp's own API.
slug: supp-support-authentication
source_filename: supp-support-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://github.com/supp-support/docs/blob/main/api-reference.md\ndocs: https://github.com/supp-support/docs/blob/main/api-reference.md\nname: Supp authentication\nnote: Historical — the API is offline since the October 2026 shutdown. No OpenAPI was ever published; schemes are read from the docs repo.\nschemes:\n- name: publishableKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  key_prefix: pk_live_\n  use: Widget and public endpoints (widget endpoints also accept api_key in the JSON body / query)\n- name: secretKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  key_prefix: sk_live_\n  use: Server-side and admin endpoints\n- name: bearerJwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  use: Dashboard and authenticated endpoints\n- name: integrationOAuth\n  type: oauth2-outbound\n  use: Supp connects to third-party tools (GitHub, Linear, Jira, Notion, Slack, Intercom) via OAuth; POST /api/integrations/connect\
  \ returns the OAuth URL. This is Supp acting as an OAuth client, not an OAuth server for Supp's own API.\n  docs: https://github.com/supp-support/docs/blob/main/integrations.md\n"
source_yaml_url: https://artifacts.apis.io/supp-support/authentication/supp-support-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Customer Service
- Artificial Intelligence
- Ticket Routing
- Intent Classification
- Help Desk
- Discontinued
---
