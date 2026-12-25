---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Forthsource Authentication
name_suffix: Authentication
oauth_flows: []
overview: Forthsource declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Forthsource
provider_slug: forthsource-io
scheme_count: 2
schemes:
- applies_to: MCP server https://app.forthsource.io/mcp (database search, risk screening, landed cost, RFQ drafting, quote comparison, category benchmarks)
  description: 'Auth: None required for database search, risk screening, landed cost, RFQ drafting, quote comparison, and category benchmarks.'
  name: none
  type: none
- applies_to: Metered JSON REST API (GET https://app.forthsource.io/api/v1/search) and the optional metered live=true pipeline searches on the MCP server
  description: For high-volume or live multi-platform scrapes via REST, authenticate with an account API key. The server card states the bearer is optional on MCP ("authentication.required false").
  format: 'Authorization: Bearer fsk_...'
  header: Authorization
  key_prefix: fsk_
  name: apiKeyBearer
  provisioning: Request a key via hello@forthsource.io (manual; no self-serve key issuance documented).
  scheme: bearer
  type: http
slug: forthsource-io-authentication
source_filename: forthsource-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://app.forthsource.io/llms.txt\ndocs: https://app.forthsource.io/docs/mcp\nname: Forthsource authentication\nschemes:\n- name: none\n  type: none\n  applies_to: MCP server https://app.forthsource.io/mcp (database search, risk screening, landed cost, RFQ drafting, quote comparison, category benchmarks)\n  description: 'Auth: None required for database search, risk screening, landed cost, RFQ drafting, quote comparison, and category benchmarks.'\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer fsk_...'\n  key_prefix: fsk_\n  applies_to: Metered JSON REST API (GET https://app.forthsource.io/api/v1/search) and the optional metered live=true pipeline searches on the MCP server\n  provisioning: Request a key via hello@forthsource.io (manual; no self-serve key issuance documented).\n  description: For high-volume or live multi-platform scrapes via REST, authenticate\
  \ with an account API key. The server card states the bearer is optional on MCP (\"authentication.required false\").\nevidence:\n- url: https://app.forthsource.io/llms.txt\n  status: 200\n- url: https://app.forthsource.io/.well-known/mcp/server-card.json\n  status: 200\n"
source_yaml_url: https://artifacts.apis.io/forthsource-io/authentication/forthsource-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Supplier Verification
- Sourcing
- Due Diligence
- China
- Importers
- Supply Chain
- MCP
---
