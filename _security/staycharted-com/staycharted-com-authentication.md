---
anonymous_access: false
api_key_in: []
api_specs:
- filename: staycharted-com-customers-api-openapi.yml
  format: yaml
  label: StayCharted Customers API
  slug: staycharted-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staycharted-com/openapi/staycharted-com-customers-api-openapi.yml
- filename: staycharted-com-models-api-openapi.yml
  format: yaml
  label: StayCharted Models API
  slug: staycharted-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staycharted-com/openapi/staycharted-com-models-api-openapi.yml
- filename: staycharted-com-partner-api-openapi.yml
  format: yaml
  label: StayCharted Partner API
  slug: staycharted-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staycharted-com/openapi/staycharted-com-partner-api-openapi.yml
- filename: staycharted-com-predictions-api-openapi.yml
  format: yaml
  label: StayCharted Predictions API
  slug: staycharted-com-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staycharted-com/openapi/staycharted-com-predictions-api-openapi.yml
- filename: staycharted-com-review-queue-api-openapi.yml
  format: yaml
  label: StayCharted Review Queue API
  slug: staycharted-com-review-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staycharted-com/openapi/staycharted-com-review-queue-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: StayCharted Authentication
name_suffix: Authentication
oauth_flows: []
overview: StayCharted secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: StayCharted
provider_slug: staycharted-com
scheme_count: 1
schemes:
- description: '`Authorization: Bearer amt_partner_…`. Issued by StayCharted; up to two live at once.'
  name: partnerKey
  scheme: bearer
  sources:
  - openapi/staycharted-com-openapi.yaml
  type: http
slug: staycharted-com-authentication
source_filename: staycharted-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/staycharted-com-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: partnerKey\n  type: http\n  scheme: bearer\n  description: '`Authorization: Bearer amt_partner_…`. Issued by StayCharted; up to two live\n    at once.'\n  sources:\n  - openapi/staycharted-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/staycharted-com/authentication/staycharted-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Privacy
- Machine Learning
- Image Processing
- Document Classification
---
