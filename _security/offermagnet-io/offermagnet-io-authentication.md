---
anonymous_access: true
api_key_in: []
api_specs:
- filename: offermagnet-io-jobs-api-openapi.yml
  format: yaml
  label: OfferMagnet Jobs API
  slug: offermagnet-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offermagnet-io/openapi/offermagnet-io-jobs-api-openapi.yml
- filename: offermagnet-io-stats-api-openapi.yml
  format: yaml
  label: OfferMagnet Stats API
  slug: offermagnet-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offermagnet-io/openapi/offermagnet-io-stats-api-openapi.yml
- filename: offermagnet-io-visa-check-api-openapi.yml
  format: yaml
  label: OfferMagnet Visa Check API
  slug: offermagnet-io-visa-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offermagnet-io/openapi/offermagnet-io-visa-check-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: OfferMagnet Authentication
name_suffix: Authentication
oauth_flows: []
overview: OfferMagnet declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OfferMagnet
provider_slug: offermagnet-io
scheme_count: 1
schemes:
- applies_to:
  - OfferMagnet Jobs API
  - OfferMagnet MCP Server
  evidence: 'Developer page: "Agents and developers can search the same index for free: no key, no sign-up." and "Endpoint: https://offermagnet.io/mcp (Streamable HTTP, no auth)."'
  type: none
slug: offermagnet-io-authentication
source_filename: offermagnet-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://offermagnet.io/developers\ndocs: https://offermagnet.io/developers\nschemes:\n- type: none\n  applies_to: [OfferMagnet Jobs API, OfferMagnet MCP Server]\n  evidence: 'Developer page: \"Agents and developers can search the same index for free: no key, no sign-up.\" and \"Endpoint: https://offermagnet.io/mcp (Streamable HTTP, no auth).\"'\nsummary: Keyless and anonymous. The OpenAPI declares no securitySchemes; MCP initialize and tools/list answered HTTP 200 without credentials. Throttling is per IP (60 requests per minute).\n"
source_yaml_url: https://artifacts.apis.io/offermagnet-io/authentication/offermagnet-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Job
- Job Search
- Recruiting
- Visa Sponsorship
- MCP
- Careers
- Artificial Intelligence
---
