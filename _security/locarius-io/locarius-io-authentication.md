---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Locarius Tickets Authentication
name_suffix: Authentication
oauth_flows: []
overview: Locarius Tickets declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Locarius Tickets
provider_slug: locarius-io
scheme_count: 2
schemes:
- applies_to: MCP server https://api.prod.locarius.io/v1/mcp
  evidence: server card "authentication":{"required":false}; README "Auth | None. Buyers check out as guests by email"
  name: none
  type: none
- algorithm: HMAC-SHA256
  applies_to: outbound order webhooks
  evidence: https://locarius.io/support
  header: X-Locarius-Signature
  name: webhook-signature
  type: hmac
slug: locarius-io-authentication
source_filename: locarius-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://api.prod.locarius.io/.well-known/mcp/server-card.json; https://github.com/Three-Hippies/locarius-mcp;\n  https://locarius.io/support\nsummary: The public MCP server requires no authentication. Organizer order webhooks are signed with an HMAC-SHA256\n  signing secret found under Settings -> Developers.\nschemes:\n- name: none\n  type: none\n  applies_to: MCP server https://api.prod.locarius.io/v1/mcp\n  evidence: server card \"authentication\":{\"required\":false}; README \"Auth | None. Buyers check out as guests by\n    email\"\n- name: webhook-signature\n  type: hmac\n  applies_to: outbound order webhooks\n  header: X-Locarius-Signature\n  algorithm: HMAC-SHA256\n  evidence: https://locarius.io/support\ndocs: https://locarius.io/support\nnote: The organizer dashboard also offers a read-only \"Data API\" with an API token (observed only in the site application\n  UI strings; no public reference documents it), so it\
  \ is not recorded as a scheme here.\n"
source_yaml_url: https://artifacts.apis.io/locarius-io/authentication/locarius-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Ticketing
- Event
- Live Events
- MCP
- Webhook
- Canada
---
