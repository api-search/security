---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Anana Authentication
name_suffix: Authentication
oauth_flows: []
overview: Anana declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Anana
provider_slug: anana
scheme_count: 1
schemes:
- authorization_host: https://auth.getanana.com
  authorization_model: 'Each request then runs with **your** Anana role: you only get answers about what you could open in Anana yourself.'
  evidence: The connector uses OAuth 2.1 with PKCE. Claude or ChatGPT gets an access token tied to your Anana user, and Anana checks it on every request.
  flow: authorizationCode
  name: oauth2
  note: The docs name role permissions (above), not OAuth scope strings. No scope list is published, so no scopes/ artifact was written. The anonymous probe of the endpoint returned 401 invalid_token (preflight, 2026-12-09).
  pkce: true
  role_permissions_named:
  - View transcripts
  - View bookings
  - View customers
  - Manage settings
  - Manage dashboards
  - Manage team
  surface: https://api.getanana.com/mcp
  type: oauth2
slug: anana-authentication
source_filename: anana-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://getanana.com/docs/ai-connectors.md\ndocs: https://getanana.com/docs/ai-connectors/setup.md\nsummary: The only documented programmatic surface is the remote MCP server at https://api.getanana.com/mcp. Users sign in with their normal Anana login on auth.getanana.com, and the server uses OAuth 2.1 with PKCE. No API keys or public REST API are documented.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: true\n  surface: https://api.getanana.com/mcp\n  authorization_host: https://auth.getanana.com\n  evidence: \"The connector uses OAuth 2.1 with PKCE. Claude or ChatGPT gets an access token tied to your Anana user, and Anana checks it on every request.\"\n  authorization_model: \"Each request then runs with **your** Anana role: you only get answers about what you could open in Anana yourself.\"\n  role_permissions_named: [View transcripts, View bookings, View customers, Manage settings, Manage\
  \ dashboards, Manage team]\n  note: The docs name role permissions (above), not OAuth scope strings. No scope list is published, so no scopes/ artifact was written. The anonymous probe of the endpoint returned 401 invalid_token (preflight, 2026-12-09).\n"
source_yaml_url: https://artifacts.apis.io/anana/authentication/anana-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Hospitality
- Hotels
- Artificial Intelligence
- AI Agents
- Revenue Management
- Sales
- Y Combinator
---
