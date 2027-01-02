---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: 2mw-io-account-api-openapi.yml
  format: yaml
  label: Two Minute Warning Account API
  slug: 2mw-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-account-api-openapi.yml
- filename: 2mw-io-brand-protection-api-openapi.yml
  format: yaml
  label: Two Minute Warning Brand protection API
  slug: 2mw-io-brand-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-brand-protection-api-openapi.yml
- filename: 2mw-io-bulk-and-provenance-api-openapi.yml
  format: yaml
  label: Two Minute Warning Bulk and provenance API
  slug: 2mw-io-bulk-and-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-bulk-and-provenance-api-openapi.yml
- filename: 2mw-io-composite-record-and-compare-api-openapi.yml
  format: yaml
  label: Two Minute Warning Composite record and compare API
  slug: 2mw-io-composite-record-and-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-composite-record-and-compare-api-openapi.yml
- filename: 2mw-io-deltas-api-openapi.yml
  format: yaml
  label: Two Minute Warning Deltas API
  slug: 2mw-io-deltas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-deltas-api-openapi.yml
- filename: 2mw-io-first-party-analysis-api-openapi.yml
  format: yaml
  label: Two Minute Warning First-party analysis API
  slug: 2mw-io-first-party-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-first-party-analysis-api-openapi.yml
- filename: 2mw-io-graph-api-openapi.yml
  format: yaml
  label: Two Minute Warning Graph API
  slug: 2mw-io-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-graph-api-openapi.yml
- filename: 2mw-io-indicators-and-infrastructure-api-openapi.yml
  format: yaml
  label: Two Minute Warning Indicators and infrastructure API
  slug: 2mw-io-indicators-and-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-indicators-and-infrastructure-api-openapi.yml
- filename: 2mw-io-lookups-api-openapi.yml
  format: yaml
  label: Two Minute Warning Lookups API
  slug: 2mw-io-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-lookups-api-openapi.yml
- filename: 2mw-io-ransomware-and-news-api-openapi.yml
  format: yaml
  label: Two Minute Warning Ransomware and news API
  slug: 2mw-io-ransomware-and-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-ransomware-and-news-api-openapi.yml
- filename: 2mw-io-resolve-and-identifiers-api-openapi.yml
  format: yaml
  label: Two Minute Warning Resolve and identifiers API
  slug: 2mw-io-resolve-and-identifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-resolve-and-identifiers-api-openapi.yml
- filename: 2mw-io-taxii-2-1-api-openapi.yml
  format: yaml
  label: Two Minute Warning TAXII 2.1 API
  slug: 2mw-io-taxii-2-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-taxii-2-1-api-openapi.yml
- filename: 2mw-io-team-api-openapi.yml
  format: yaml
  label: Two Minute Warning Team API
  slug: 2mw-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-team-api-openapi.yml
- filename: 2mw-io-vulnerability-intelligence-api-openapi.yml
  format: yaml
  label: Two Minute Warning Vulnerability intelligence API
  slug: 2mw-io-vulnerability-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-vulnerability-intelligence-api-openapi.yml
- filename: 2mw-io-watchlist-alerts-api-openapi.yml
  format: yaml
  label: Two Minute Warning Watchlist alerts API
  slug: 2mw-io-watchlist-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-watchlist-alerts-api-openapi.yml
- filename: 2mw-io-webhooks-api-openapi.yml
  format: yaml
  label: Two Minute Warning Webhooks API
  slug: 2mw-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2mw-io/openapi/2mw-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Two Minute Warning Authentication
name_suffix: Authentication
oauth_flows: []
overview: Two Minute Warning secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Two Minute Warning
provider_slug: 2mw-io
scheme_count: 2
schemes:
- description: 'Authorization: Bearer tmw_live_... (X-API-Key: tmw_live_... works too; when both are sent, the Authorization header is used)'
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/2mw-io-openapi.yml
  type: http
- description: 'X-API-Key: tmw_live_... (the same key; use it or Authorization: Bearer, either works)'
  in: header
  name: headerKey
  parameter: X-API-Key
  sources:
  - openapi/2mw-io-openapi.yml
  type: apiKey
slug: 2mw-io-authentication
source_filename: 2mw-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/2mw-io-openapi.yml; https://2mw.io/docs (Authentication)\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer tmw_live_... (X-API-Key: tmw_live_... works too; when both are sent, the Authorization header is used)'\n  sources:\n  - openapi/2mw-io-openapi.yml\n- name: headerKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'X-API-Key: tmw_live_... (the same key; use it or Authorization: Bearer, either works)'\n  sources:\n  - openapi/2mw-io-openapi.yml\ndocs: https://2mw.io/docs\nnotes:\n- Keys are issued on signup; after checkout or free-tier sign-up an email sign-in link opens the dashboard where the key is shown.\n- Always send your key in a header, never in the web address.\n- Rotate from the dashboard at any time; usage counters and subscription state are preserved across rotation.\n\
  - Account routes (/account/*, /auth/accept-invite) use the dashboard session token, not the API key, and are served from https://f1tym1.com only.\n- 'Key prefix: tmw_live_.'\n"
source_yaml_url: https://artifacts.apis.io/2mw-io/authentication/2mw-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Threat Intelligence
- Cybersecurity
- Vulnerabilities
- MCP
- TAXII
- Malware Analysis
- Ransomware
---
