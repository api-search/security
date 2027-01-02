---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: oddspull-com-account-api-openapi.yml
  format: yaml
  label: OddsPull Account API
  slug: oddspull-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-account-api-openapi.yml
- filename: oddspull-com-books-api-openapi.yml
  format: yaml
  label: OddsPull Books API
  slug: oddspull-com-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-books-api-openapi.yml
- filename: oddspull-com-changes-api-openapi.yml
  format: yaml
  label: OddsPull Changes API
  slug: oddspull-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-changes-api-openapi.yml
- filename: oddspull-com-events-api-openapi.yml
  format: yaml
  label: OddsPull Events API
  slug: oddspull-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-events-api-openapi.yml
- filename: oddspull-com-health-api-openapi.yml
  format: yaml
  label: OddsPull Health API
  slug: oddspull-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-health-api-openapi.yml
- filename: oddspull-com-history-api-openapi.yml
  format: yaml
  label: OddsPull History API
  slug: oddspull-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-history-api-openapi.yml
- filename: oddspull-com-leagues-api-openapi.yml
  format: yaml
  label: OddsPull Leagues API
  slug: oddspull-com-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-leagues-api-openapi.yml
- filename: oddspull-com-markets-api-openapi.yml
  format: yaml
  label: OddsPull Markets API
  slug: oddspull-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-markets-api-openapi.yml
- filename: oddspull-com-mcp-api-openapi.yml
  format: yaml
  label: OddsPull MCP API
  slug: oddspull-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-mcp-api-openapi.yml
- filename: oddspull-com-odds-api-openapi.yml
  format: yaml
  label: OddsPull Odds API
  slug: oddspull-com-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-odds-api-openapi.yml
- filename: oddspull-com-participants-api-openapi.yml
  format: yaml
  label: OddsPull Participants API
  slug: oddspull-com-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-participants-api-openapi.yml
- filename: oddspull-com-scores-api-openapi.yml
  format: yaml
  label: OddsPull Scores API
  slug: oddspull-com-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-scores-api-openapi.yml
- filename: oddspull-com-sport-keys-api-openapi.yml
  format: yaml
  label: OddsPull Sport Keys API
  slug: oddspull-com-sport-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-sport-keys-api-openapi.yml
- filename: oddspull-com-sports-api-openapi.yml
  format: yaml
  label: OddsPull Sports API
  slug: oddspull-com-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-sports-api-openapi.yml
- filename: oddspull-com-status-api-openapi.yml
  format: yaml
  label: OddsPull Status API
  slug: oddspull-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-status-api-openapi.yml
- filename: oddspull-com-stream-api-openapi.yml
  format: yaml
  label: OddsPull Stream API
  slug: oddspull-com-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddspull-com/openapi/oddspull-com-stream-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: OddsPull Authentication
name_suffix: Authentication
oauth_flows: []
overview: OddsPull secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: OddsPull
provider_slug: oddspull-com
scheme_count: 2
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/oddspull-com-openapi.json
  type: http
- in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/oddspull-com-openapi.json
  type: apiKey
slug: oddspull-com-authentication
source_filename: oddspull-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: derived\nsource: openapi/oddspull-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/oddspull-com-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/oddspull-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/oddspull-com/authentication/oddspull-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Sports
- Odds
- Betting
---
