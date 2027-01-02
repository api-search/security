---
anonymous_access: false
api_key_in: []
api_specs:
- filename: arstdata-com-catalog-api-openapi.yml
  format: yaml
  label: ARST Data Catalog API
  slug: arstdata-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arstdata-com/openapi/arstdata-com-catalog-api-openapi.yml
- filename: arstdata-com-certificates-api-openapi.yml
  format: yaml
  label: ARST Data Certificates API
  slug: arstdata-com-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arstdata-com/openapi/arstdata-com-certificates-api-openapi.yml
- filename: arstdata-com-meta-api-openapi.yml
  format: yaml
  label: ARST Data Meta API
  slug: arstdata-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arstdata-com/openapi/arstdata-com-meta-api-openapi.yml
- filename: arstdata-com-valuation-api-openapi.yml
  format: yaml
  label: ARST Data Valuation API
  slug: arstdata-com-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arstdata-com/openapi/arstdata-com-valuation-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ARST Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: ARST Data secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ARST Data
provider_slug: arstdata-com
scheme_count: 1
schemes:
- description: 'API key: sk_live_… for real valuations, sk_test_… for free sample data.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/arstdata-com-openapi.json
  type: http
slug: arstdata-com-authentication
source_filename: arstdata-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/arstdata-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key: sk_live_… for real valuations, sk_test_… for free sample data.'\n  sources:\n  - openapi/arstdata-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/arstdata-com/authentication/arstdata-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Automotive
- Valuation
- Data
---
