---
anonymous_access: false
api_key_in: []
api_specs:
- filename: roofcostdata-com-roof-quote-checker-openapi.yml
  format: yaml
  label: Roof Quote Checker Connector
  slug: roof-quote-checker
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roofcostdata-com/openapi/roofcostdata-com-roof-quote-checker-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Roof Cost Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: Roof Cost Data secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Roof Cost Data
provider_slug: roofcostdata-com
scheme_count: 1
schemes:
- description: Server-to-server integration key arranged with Roof Cost Data for an approved integration.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/roofcostdata-com-roof-quote-checker-openapi.yml
  type: http
slug: roofcostdata-com-authentication
source_filename: roofcostdata-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/roofcostdata-com-roof-quote-checker-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Server-to-server integration key arranged with Roof Cost Data for an approved\n    integration.\n  sources:\n  - openapi/roofcostdata-com-roof-quote-checker-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/roofcostdata-com/authentication/roofcostdata-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Roofing
- Home Improvement
- Construction Costs
- Cost Estimation
- Real Estate
---
