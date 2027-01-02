---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: anakin-agentic-search-api-openapi.yml
  format: yaml
  label: Anakin Agentic Search API
  slug: anakin-agentic-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-agentic-search-api-openapi.yml
- filename: anakin-ai-visibility-api-openapi.yml
  format: yaml
  label: Anakin AI Visibility API
  slug: anakin-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-ai-visibility-api-openapi.yml
- filename: anakin-browser-automation-api-openapi.yml
  format: yaml
  label: Anakin Browser Automation API
  slug: anakin-browser-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-browser-automation-api-openapi.yml
- filename: anakin-browser-sessions-api-openapi.yml
  format: yaml
  label: Anakin Browser Sessions API
  slug: anakin-browser-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-browser-sessions-api-openapi.yml
- filename: anakin-crawl-api-openapi.yml
  format: yaml
  label: Anakin Crawl API
  slug: anakin-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-crawl-api-openapi.yml
- filename: anakin-map-api-openapi.yml
  format: yaml
  label: Anakin Map API
  slug: anakin-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-map-api-openapi.yml
- filename: anakin-monitoring-api-openapi.yml
  format: yaml
  label: Anakin Monitoring API
  slug: anakin-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-monitoring-api-openapi.yml
- filename: anakin-scrape-api-openapi.yml
  format: yaml
  label: Anakin Scrape API
  slug: anakin-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-scrape-api-openapi.yml
- filename: anakin-search-api-openapi.yml
  format: yaml
  label: Anakin Search API
  slug: anakin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-search-api-openapi.yml
- filename: anakin-wire-api-openapi.yml
  format: yaml
  label: Anakin Wire API
  slug: anakin-wire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-wire-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Anakin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Anakin secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Anakin
provider_slug: anakin
scheme_count: 2
schemes:
- accepted_header_variants:
  - X-API-Key
  - X-Api-Key
  - Api-Key
  - API-Key
  - X-Access-Key
  - Access-Key
  - apikey
  - api_key
  - Authorization (Bearer / API-Key / ApiKey prefix, or raw)
  description: Anakin API key. Get a free one at https://anakin.io/dashboard (300 credits, no card required).
  in: header
  key_prefix: ak-
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/anakin-openapi.yml
  - https://anakin.io/docs/api-reference/error-responses
  type: apiKey
- description: 'For /v1/browser-connect (WebSocket): ?api_key=, ?apikey=, or ?token= query parameters also work.'
  in: query
  name: WebSocketQueryKey
  parameter: api_key
  sources:
  - https://anakin.io/docs/api-reference/error-responses
  type: apiKey
slug: anakin-authentication
source_filename: anakin-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://anakin.io/docs/api-reference/error-responses\ndocs: https://anakin.io/docs/api-reference/error-responses\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  key_prefix: ak-\n  description: Anakin API key. Get a free one at https://anakin.io/dashboard (300 credits, no card required).\n  accepted_header_variants:\n  - X-API-Key\n  - X-Api-Key\n  - Api-Key\n  - API-Key\n  - X-Access-Key\n  - Access-Key\n  - apikey\n  - api_key\n  - Authorization (Bearer / API-Key / ApiKey prefix, or raw)\n  sources:\n  - openapi/anakin-openapi.yml\n  - https://anakin.io/docs/api-reference/error-responses\n- name: WebSocketQueryKey\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: 'For /v1/browser-connect (WebSocket): ?api_key=, ?apikey=, or ?token= query parameters also work.'\n  sources:\n  - https://anakin.io/docs/api-reference/error-responses\n\
  notes:\n- Webhook deliveries are signed with X-Anakin-Signature, sha256= + hex HMAC_SHA256(secret, rawBody), endpoint secrets prefixed whsec_ (https://anakin.io/docs/api-reference/webhooks).\n- The remote MCP connector at mcp.anakin.io uses an OAuth flow for Claude and non-Claude MCP clients, each receiving its own revocable API key (changelog, Jul 21, 2026). The REST API itself documents no\n  OAuth scopes.\n- Zero Touch is documented as a keyless tier (\"No key, no signup. Scrape or run an action in one call.\").\nsee_also:\n- https://anakin.io/docs/integrations/ai-agents/zero-touch\n- https://anakin.io/changelog\n"
source_yaml_url: https://artifacts.apis.io/anakin/authentication/anakin-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Web Scraping
- Web Crawling
- Web Data
- AI Agents
- Search
- Browser Automation
- Y Combinator
---
