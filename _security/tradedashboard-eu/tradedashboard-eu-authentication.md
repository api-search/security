---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: tradedashboard-eu-api-key-api-openapi.yml
  format: yaml
  label: EU Trade Explorer API Key API
  slug: tradedashboard-eu-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-api-key-api-openapi.yml
- filename: tradedashboard-eu-auth-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Auth API
  slug: tradedashboard-eu-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-auth-api-openapi.yml
- filename: tradedashboard-eu-autonomy-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Autonomy API
  slug: tradedashboard-eu-autonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-autonomy-api-openapi.yml
- filename: tradedashboard-eu-concentration-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Concentration API
  slug: tradedashboard-eu-concentration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-concentration-api-openapi.yml
- filename: tradedashboard-eu-dashboard-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Dashboard API
  slug: tradedashboard-eu-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-dashboard-api-openapi.yml
- filename: tradedashboard-eu-oauth-api-openapi.yml
  format: yaml
  label: EU Trade Explorer OAuth API
  slug: tradedashboard-eu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-oauth-api-openapi.yml
- filename: tradedashboard-eu-production-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Production API
  slug: tradedashboard-eu-production-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-production-api-openapi.yml
- filename: tradedashboard-eu-reference-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Reference API
  slug: tradedashboard-eu-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-reference-api-openapi.yml
- filename: tradedashboard-eu-reports-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Reports API
  slug: tradedashboard-eu-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-reports-api-openapi.yml
- filename: tradedashboard-eu-searches-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Searches API
  slug: tradedashboard-eu-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-searches-api-openapi.yml
- filename: tradedashboard-eu-subcodes-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Subcodes API
  slug: tradedashboard-eu-subcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-subcodes-api-openapi.yml
- filename: tradedashboard-eu-theme-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Theme API
  slug: tradedashboard-eu-theme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-theme-api-openapi.yml
- filename: tradedashboard-eu-volatility-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Volatility API
  slug: tradedashboard-eu-volatility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-volatility-api-openapi.yml
- filename: tradedashboard-eu-vulnerability-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Vulnerability API
  slug: tradedashboard-eu-vulnerability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-vulnerability-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: EU Trade Explorer Authentication
name_suffix: Authentication
oauth_flows: []
overview: EU Trade Explorer secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: EU Trade Explorer
provider_slug: tradedashboard-eu
scheme_count: 3
schemes:
- description: A personal API key (`eut_...`) or an OAuth 2.1 access token (see `/.well-known/oauth-authorization-server`).
  name: bearer
  scheme: bearer
  sources:
  - openapi/tradedashboard-eu-openapi.json
  type: http
- description: A personal API key (`eut_...`).
  in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/tradedashboard-eu-openapi.json
  type: apiKey
- description: The dashboard's sign-in session, set by `POST /api/auth/login`.
  in: cookie
  name: session
  parameter: td_session
  sources:
  - openapi/tradedashboard-eu-openapi.json
  type: apiKey
slug: tradedashboard-eu-authentication
source_filename: tradedashboard-eu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tradedashboard-eu-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A personal API key (`eut_...`) or an OAuth 2.1 access token (see `/.well-known/oauth-authorization-server`).\n  sources:\n  - openapi/tradedashboard-eu-openapi.json\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: A personal API key (`eut_...`).\n  sources:\n  - openapi/tradedashboard-eu-openapi.json\n- name: session\n  type: apiKey\n  in: cookie\n  parameter: td_session\n  description: The dashboard's sign-in session, set by `POST /api/auth/login`.\n  sources:\n  - openapi/tradedashboard-eu-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tradedashboard-eu/authentication/tradedashboard-eu-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Trade
- Data
- Eurostat
- Analytics
---
