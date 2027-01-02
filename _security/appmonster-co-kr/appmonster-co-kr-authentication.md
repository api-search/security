---
anonymous_access: false
api_key_in: []
api_specs:
- filename: appmonster-co-kr-calendar-api-openapi.yml
  format: yaml
  label: Appmonster Calendar API
  slug: appmonster-co-kr-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-calendar-api-openapi.yml
- filename: appmonster-co-kr-delivery-api-openapi.yml
  format: yaml
  label: Appmonster Delivery API
  slug: appmonster-co-kr-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-delivery-api-openapi.yml
- filename: appmonster-co-kr-hwp-api-openapi.yml
  format: yaml
  label: Appmonster Hwp API
  slug: appmonster-co-kr-hwp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-hwp-api-openapi.yml
- filename: appmonster-co-kr-japan-api-openapi.yml
  format: yaml
  label: Appmonster Japan API
  slug: appmonster-co-kr-japan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-japan-api-openapi.yml
- filename: appmonster-co-kr-ofd-api-openapi.yml
  format: yaml
  label: Appmonster Ofd API
  slug: appmonster-co-kr-ofd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-ofd-api-openapi.yml
- filename: appmonster-co-kr-public-data-api-openapi.yml
  format: yaml
  label: Appmonster Public Data API
  slug: appmonster-co-kr-public-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-public-data-api-openapi.yml
- filename: appmonster-co-kr-requests-api-openapi.yml
  format: yaml
  label: Appmonster Requests API
  slug: appmonster-co-kr-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-requests-api-openapi.yml
- filename: appmonster-co-kr-trade-api-openapi.yml
  format: yaml
  label: Appmonster Trade API
  slug: appmonster-co-kr-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-trade-api-openapi.yml
- filename: appmonster-co-kr-usage-api-openapi.yml
  format: yaml
  label: Appmonster Usage API
  slug: appmonster-co-kr-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-usage-api-openapi.yml
- filename: appmonster-co-kr-world-api-openapi.yml
  format: yaml
  label: Appmonster World API
  slug: appmonster-co-kr-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appmonster-co-kr/openapi/appmonster-co-kr-world-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Appmonster Authentication
name_suffix: Authentication
oauth_flows: []
overview: Appmonster secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Appmonster
provider_slug: appmonster-co-kr
scheme_count: 1
schemes:
- description: Optional OK Agent key (ok_…)
  name: bearer
  scheme: bearer
  sources:
  - openapi/appmonster-co-kr-kmcp-tools-openapi.yml
  - openapi/appmonster-co-kr-ok-agent-approval-openapi.yml
  type: http
slug: appmonster-co-kr-authentication
source_filename: appmonster-co-kr-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/appmonster-co-kr-kmcp-tools-openapi.yml, openapi/appmonster-co-kr-ok-agent-approval-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Optional OK Agent key (ok_…)\n  sources:\n  - openapi/appmonster-co-kr-kmcp-tools-openapi.yml\n  - openapi/appmonster-co-kr-ok-agent-approval-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/appmonster-co-kr/authentication/appmonster-co-kr-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- MCP
- AI Agents
- Human-in-the-loop
- Approvals
- South Korea
- E-Commerce
- App Development
- Holidays
- Business Days
---
