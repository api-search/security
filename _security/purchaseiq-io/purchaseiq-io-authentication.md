---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PurchaseIQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: PurchaseIQ declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PurchaseIQ
provider_slug: purchaseiq-io
scheme_count: 2
schemes:
- description: No account or key needed for the free tier, metered per IP. Protocol handshakes (initialize, tools/list) are always free; only tools/call counts.
  name: anonymous-free-tier
  type: none
- description: An API key sent to the same MCP endpoint (https://purchaseiq.io/api/mcp) removes the daily limit. The docs page says the key "Also covers the REST API", but no REST API reference is published.
  format: 'Authorization: Bearer <key>'
  header: Authorization
  in: header
  name: bearerApiKey
  obtain: https://purchaseiq.io/mcp
  scheme: bearer
  type: http
slug: purchaseiq-io-authentication
source_filename: purchaseiq-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://raw.githubusercontent.com/mrgoodie/purchaseiq-mcp/HEAD/README.md\ndocs: https://purchaseiq.io/mcp\nschemes:\n- name: anonymous-free-tier\n  type: none\n  description: No account or key needed for the free tier, metered per IP. Protocol handshakes (initialize, tools/list) are always free; only tools/call counts.\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <key>'\n  description: An API key sent to the same MCP endpoint (https://purchaseiq.io/api/mcp) removes the daily limit. The docs page says the key \"Also covers the REST API\", but no REST API reference is published.\n  obtain: https://purchaseiq.io/mcp\nnote: Read from the provider's MCP docs page (rendered) and the README of its MCP registry repo. No OAuth, no scopes and no key-prefix or test-key scheme are documented.\n"
source_yaml_url: https://artifacts.apis.io/purchaseiq-io/authentication/purchaseiq-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- E-Commerce
- Fraud Prevention
- Trust and Safety
- Product Recalls
- Consumer Protection
- MCP
- AI Agents
---
