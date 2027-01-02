---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sentedge-historical-api-openapi.yml
  format: yaml
  label: SentEdge Historical API
  slug: sentedge-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentedge/openapi/sentedge-historical-api-openapi.yml
- filename: sentedge-latest-api-openapi.yml
  format: yaml
  label: SentEdge Latest API
  slug: sentedge-latest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentedge/openapi/sentedge-latest-api-openapi.yml
- filename: sentedge-widget-api-openapi.yml
  format: yaml
  label: SentEdge Widget API
  slug: sentedge-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentedge/openapi/sentedge-widget-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SentEdge Authentication
name_suffix: Authentication
oauth_flows: []
overview: SentEdge secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SentEdge
provider_slug: sentedge
scheme_count: 1
schemes:
- description: Send your SentEdge API key as the Bearer token in the Authorization header.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/sentedge-openapi.json
  type: http
slug: sentedge-authentication
source_filename: sentedge-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: openapi/sentedge-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Send your SentEdge API key as the Bearer token in the Authorization header.\n  sources:\n  - openapi/sentedge-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sentedge/authentication/sentedge-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Cryptocurrency
- Sentiment
- Data
---
