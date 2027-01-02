---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: getleads-io-email-api-openapi.yml
  format: yaml
  label: GetLeads Email API
  slug: getleads-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-email-api-openapi.yml
- filename: getleads-io-enrich-api-openapi.yml
  format: yaml
  label: GetLeads Enrich API
  slug: getleads-io-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-enrich-api-openapi.yml
- filename: getleads-io-followers-api-openapi.yml
  format: yaml
  label: GetLeads Followers API
  slug: getleads-io-followers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-followers-api-openapi.yml
- filename: getleads-io-jobs-api-openapi.yml
  format: yaml
  label: GetLeads Jobs API
  slug: getleads-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-jobs-api-openapi.yml
- filename: getleads-io-lookup-api-openapi.yml
  format: yaml
  label: GetLeads Lookup API
  slug: getleads-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-lookup-api-openapi.yml
- filename: getleads-io-profile-monitoring-api-openapi.yml
  format: yaml
  label: GetLeads Profile Monitoring API
  slug: getleads-io-profile-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-profile-monitoring-api-openapi.yml
- filename: getleads-io-search-api-openapi.yml
  format: yaml
  label: GetLeads Search API
  slug: getleads-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-search-api-openapi.yml
- filename: getleads-io-signals-api-openapi.yml
  format: yaml
  label: GetLeads Signals API
  slug: getleads-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-signals-api-openapi.yml
- filename: getleads-io-social-engagement-api-openapi.yml
  format: yaml
  label: GetLeads Social Engagement API
  slug: getleads-io-social-engagement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-social-engagement-api-openapi.yml
- filename: getleads-io-usage-api-openapi.yml
  format: yaml
  label: GetLeads Usage API
  slug: getleads-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-usage-api-openapi.yml
- filename: getleads-io-zeroclick-api-openapi.yml
  format: yaml
  label: GetLeads Zeroclick API
  slug: getleads-io-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-zeroclick-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: GetLeads Authentication
name_suffix: Authentication
oauth_flows: []
overview: GetLeads secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: GetLeads
provider_slug: getleads-io
scheme_count: 2
schemes:
- description: API key in format `glb_live_{keyId}_{secret}`.
  in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/getleads-io-openapi.yml
  type: apiKey
- description: 'API key as Bearer token: `Authorization: Bearer glb_live_...`'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/getleads-io-openapi.yml
  type: http
slug: getleads-io-authentication
source_filename: getleads-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/getleads-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key in format `glb_live_{keyId}_{secret}`.\n  sources:\n  - openapi/getleads-io-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key as Bearer token: `Authorization: Bearer glb_live_...`'\n  sources:\n  - openapi/getleads-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/getleads-io/authentication/getleads-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- B2B Data
- Lead Generation
- Contact Data
- Data Enrichment
- Sales Intelligence
- MCP
- Agent-Native
- Email Verification
- Signals
---
