---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: rolling-insights-com-openapi.yml
  format: yaml
  label: DataFeeds REST API
  slug: datafeeds-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rolling-insights-com/openapi/rolling-insights-com-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Sports DataFeeds by Rolling Insights Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sports DataFeeds by Rolling Insights secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sports DataFeeds by Rolling Insights
provider_slug: rolling-insights-com
scheme_count: 1
schemes:
- description: Your `RSC_token`, passed as a query parameter on every request. See the **Authentication** section for how to obtain and use one.
  in: query
  name: RSC_token
  parameter: RSC_token
  sources:
  - openapi/rolling-insights-com-openapi.yml
  type: apiKey
slug: rolling-insights-com-authentication
source_filename: rolling-insights-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/rolling-insights-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - query\nschemes:\n- name: RSC_token\n  type: apiKey\n  in: query\n  parameter: RSC_token\n  description: Your `RSC_token`, passed as a query parameter on every request. See the **Authentication**\n    section for how to obtain and use one.\n  sources:\n  - openapi/rolling-insights-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/rolling-insights-com/authentication/rolling-insights-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Sports
- Sports Data
- Fantasy Sports
- Live Scores
- MCP
- Agent Skills
---
