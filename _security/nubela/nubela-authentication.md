---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nubela-company-api-api-openapi.yml
  format: yaml
  label: NinjaPear Company API
  slug: nubela-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-company-api-api-openapi.yml
- filename: nubela-competitor-api-api-openapi.yml
  format: yaml
  label: NinjaPear Competitor API
  slug: nubela-competitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-competitor-api-api-openapi.yml
- filename: nubela-customer-api-api-openapi.yml
  format: yaml
  label: NinjaPear Customer API
  slug: nubela-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-customer-api-api-openapi.yml
- filename: nubela-employee-api-api-openapi.yml
  format: yaml
  label: NinjaPear Employee API
  slug: nubela-employee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-employee-api-api-openapi.yml
- filename: nubela-product-api-api-openapi.yml
  format: yaml
  label: NinjaPear Product API
  slug: nubela-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-product-api-api-openapi.yml
- filename: nubela-monitor-api-api-openapi.yml
  format: yaml
  label: NinjaPear Monitor API
  slug: nubela-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-monitor-api-api-openapi.yml
- filename: nubela-contact-api-api-openapi.yml
  format: yaml
  label: NinjaPear Contact API
  slug: nubela-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-contact-api-api-openapi.yml
- filename: nubela-meta-api-api-openapi.yml
  format: yaml
  label: NinjaPear Meta API
  slug: nubela-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nubela/openapi/nubela-meta-api-api-openapi.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Nubela Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nubela secures its APIs with http and apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Nubela
provider_slug: nubela
scheme_count: 3
schemes:
- description: API key sent as a bearer token in the Authorization header. Keys are issued in the API section of the dashboard.
  key_management: https://nubela.co/dashboard
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/_original/nubela-openapi.yaml
  type: http
- applies_to:
  - getRssFeed
  - getJsonFeed
  description: Private Monitor feeds (rss.xml and feed.json) do not use bearer authentication; they take a token query parameter. Public feeds need no credential.
  in: query
  name: feedToken
  parameter: token
  sources:
  - openapi/_original/nubela-openapi.yaml
  type: apiKey
- applies_to:
  - https://nubela.co/mcp
  description: 'The hosted MCP server accepts the same API key as Authorization: Bearer, the X-API-Key header, or the api_key query parameter. Bearer is recommended for Codex, OpenCode and Claude Code.'
  name: mcpKey
  sources:
  - https://nubela.co/docs#ai-agent-integrations
  type: apiKey
slug: nubela-authentication
source_filename: nubela-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://nubela.co/docs#authentication\n- https://nubela.co/api/openapi3.yaml\ndocs: https://nubela.co/docs#authentication\nsummary:\n  types:\n  - http\n  - apiKey\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key sent as a bearer token in the Authorization header. Keys are issued in the API section of\n    the dashboard.\n  key_management: https://nubela.co/dashboard\n  sources:\n  - openapi/_original/nubela-openapi.yaml\n- name: feedToken\n  type: apiKey\n  in: query\n  parameter: token\n  description: Private Monitor feeds (rss.xml and feed.json) do not use bearer authentication; they take a token\n    query parameter. Public feeds need no credential.\n  applies_to:\n  - getRssFeed\n  - getJsonFeed\n  sources:\n  - openapi/_original/nubela-openapi.yaml\n- name: mcpKey\n  type: apiKey\n  description: 'The hosted MCP server accepts the same API key as Authorization: Bearer, the X-API-Key\
  \ header, or\n    the api_key query parameter. Bearer is recommended for Codex, OpenCode and Claude Code.'\n  applies_to:\n  - https://nubela.co/mcp\n  sources:\n  - https://nubela.co/docs#ai-agent-integrations\n"
source_yaml_url: https://artifacts.apis.io/nubela/authentication/nubela-authentication.yml
summary_line: http/apiKey · 3 schemes
tags:
- Companies
- Company Data
- Competitive Intelligence
- Data
- Data Enrichment
- Monitoring
- People
---
