---
anonymous_access: true
api_key_in: []
api_specs:
- filename: listingrail-com-openapi.yml
  format: yaml
  label: GrantPulse Federal Grant Alerts API
  slug: grantpulse-federal-grant-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listingrail-com/openapi/listingrail-com-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ListingRail Authentication
name_suffix: Authentication
oauth_flows: []
overview: ListingRail declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ListingRail
provider_slug: listingrail-com
scheme_count: 2
schemes:
- description: Free public tier returns up to 10 rows/call with no key.
  type: none
- alternate_header: X-API-Key
  description: Subscriber key unlocks 50 rows/call + daily alerts.
  header: Authorization
  scheme: bearer
  type: http
slug: listingrail-com-authentication
source_filename: listingrail-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: GrantPulse authentication\ngenerated: '2026-12-16'\nmethod: searched\nsource: https://grants.listingrail.com/.well-known/mcp/server-card.json\ndocs: https://grants.listingrail.com/llms.txt\nschemes:\n- type: none\n  description: Free public tier returns up to 10 rows/call with no key.\n- type: http\n  scheme: bearer\n  header: Authorization\n  alternate_header: X-API-Key\n  description: Subscriber key unlocks 50 rows/call + daily alerts.\nnote: The published OpenAPI declares no securitySchemes; auth is stated in the MCP\n  server card and llms.txt.\n"
source_yaml_url: https://artifacts.apis.io/listingrail-com/authentication/listingrail-com-authentication.yml
summary_line: 2 schemes
tags:
- Grants
- Government
- Non-Profit
- Alerts
- Usaspending
- MCP
- Federal Funding
- Business Filings
- Public Records
---
