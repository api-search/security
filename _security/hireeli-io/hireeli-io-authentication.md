---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hireeli-io-partner-api-openapi.yml
  format: yaml
  label: Eli Partner API
  slug: hireeli-io-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireeli-io/openapi/hireeli-io-partner-api-openapi.yml
- filename: hireeli-io-hub-api-openapi.yml
  format: yaml
  label: Eli Hub public API
  slug: hireeli-io-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hireeli-io/openapi/hireeli-io-hub-api-openapi.yml
auth_types:
- http
- none
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Eli Authentication
name_suffix: Authentication
oauth_flows: []
overview: Eli secures its APIs with http and none across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Eli
provider_slug: hireeli-io
scheme_count: 1
schemes:
- api: Eli Partner API
  description: A partner API key from your partner settings screen. A key that starts with eli_test_ works on sandbox data only, one that starts with eli_live_ on live data only.
  key_prefixes:
    live: eli_live_
    sandbox: eli_test_
  key_scopes:
  - grants: Read merchants
    scope: merchants:read
  - grants: Add and remove merchants, make links
    scope: merchants:write
  - grants: Read events
    scope: events:read
  - grants: Manage webhooks
    scope: webhooks:write
  max_active_keys: 10
  name: partnerKey
  rotation: Make a new key, move the server to it, then revoke the old one. A revoked key stops at once.
  scheme: bearer
  scopes_note: Scopes are fixed when a key is made. These are API-key scopes, not OAuth scopes.
  sources:
  - openapi/hireeli-io-partner-api-openapi.yml
  type: http
slug: hireeli-io-authentication
source_filename: hireeli-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.hireeli.io/developers/partners/docs\ndocs: https://www.hireeli.io/developers/partners/docs\nsummary:\n  types:\n  - http\n  - none\n  keyless:\n  - Eli Hub public API\n  - Eli Hub MCP\n  - Eli Free Agent Test MCP\nschemes:\n- name: partnerKey\n  type: http\n  scheme: bearer\n  api: Eli Partner API\n  description: A partner API key from your partner settings screen. A key that starts with eli_test_ works on sandbox data only, one that starts\n    with eli_live_ on live data only.\n  key_prefixes:\n    sandbox: eli_test_\n    live: eli_live_\n  key_scopes:\n  - scope: merchants:read\n    grants: Read merchants\n  - scope: merchants:write\n    grants: Add and remove merchants, make links\n  - scope: events:read\n    grants: Read events\n  - scope: webhooks:write\n    grants: Manage webhooks\n  scopes_note: Scopes are fixed when a key is made. These are API-key scopes, not OAuth scopes.\n  max_active_keys: 10\n  rotation:\
  \ Make a new key, move the server to it, then revoke the old one. A revoked key stops at once.\n  sources:\n  - openapi/hireeli-io-partner-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/hireeli-io/authentication/hireeli-io-authentication.yml
summary_line: http/none · 1 scheme
tags:
- Agentic Commerce
- Artificial Intelligence
- E-Commerce
- Shopping
- MCP
- Product Search
- Partners
---
