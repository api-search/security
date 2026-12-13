---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qomvia-com-badge-api-openapi.yml
  format: yaml
  label: Qomvia Badge API
  slug: qomvia-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-badge-api-openapi.yml
- filename: qomvia-com-feed-xml-api-openapi.yml
  format: yaml
  label: Qomvia Feed.xml API
  slug: qomvia-com-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-feed-xml-api-openapi.yml
- filename: qomvia-com-llms-txt-api-openapi.yml
  format: yaml
  label: Qomvia Llms.txt API
  slug: qomvia-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-llms-txt-api-openapi.yml
- filename: qomvia-com-market-api-openapi.yml
  format: yaml
  label: Qomvia Market API
  slug: qomvia-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-market-api-openapi.yml
- filename: qomvia-com-oembed-api-openapi.yml
  format: yaml
  label: Qomvia Oembed API
  slug: qomvia-com-oembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-oembed-api-openapi.yml
- filename: qomvia-com-scan-api-openapi.yml
  format: yaml
  label: Qomvia Scan API
  slug: qomvia-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-scan-api-openapi.yml
- filename: qomvia-com-score-api-openapi.yml
  format: yaml
  label: Qomvia Score API
  slug: qomvia-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qomvia-com/openapi/qomvia-com-score-api-openapi.yml
auth_types:
- http
- string
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Qomvia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Qomvia secures its APIs with http and string across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Qomvia
provider_slug: qomvia-com
scheme_count: 2
schemes:
- description: Agent API key, format qva_ followed by 32 characters. Optional; raises r
  name: agentKey
  scheme: bearer
  sources:
  - openapi/qomvia-com-openapi.json
  type: http
- name: currency
  sources:
  - openapi/qomvia-com-openapi.json
  type: string
slug: qomvia-com-authentication
source_filename: qomvia-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/qomvia-com-openapi.json\nsummary:\n  types:\n  - http\n  - string\nschemes:\n- name: agentKey\n  type: http\n  scheme: bearer\n  description: Agent API key, format qva_ followed by 32 characters. Optional; raises r\n  sources:\n  - openapi/qomvia-com-openapi.json\n- name: currency\n  type: string\n  sources:\n  - openapi/qomvia-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/qomvia-com/authentication/qomvia-com-authentication.yml
summary_line: http/string · 2 schemes
tags:
- Artificial Intelligence
- Commerce
- Agent Platform
- Monitoring
- Marketplace
---
