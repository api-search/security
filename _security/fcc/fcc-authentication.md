---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: fcc-am-pattern-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Am Pattern API
  slug: fcc-am-pattern-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-am-pattern-api-openapi.yml
- filename: fcc-antenna-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Antenna API
  slug: fcc-antenna-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-antenna-api-openapi.yml
- filename: fcc-area-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Area API
  slug: fcc-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-area-api-openapi.yml
- filename: fcc-block-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Block API
  slug: fcc-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-block-api-openapi.yml
- filename: fcc-coordinate-conversion-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Coordinate Conversion API
  slug: fcc-coordinate-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-coordinate-conversion-api-openapi.yml
- filename: fcc-coverage-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Coverage API
  slug: fcc-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-coverage-api-openapi.yml
- filename: fcc-distance-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Distance API
  slug: fcc-distance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-distance-api-openapi.yml
- filename: fcc-elevation-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Elevation API
  slug: fcc-elevation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-elevation-api-openapi.yml
- filename: fcc-entity-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Entity API
  slug: fcc-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-entity-api-openapi.yml
- filename: fcc-haat-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Haat API
  slug: fcc-haat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-haat-api-openapi.yml
- filename: fcc-profile-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Profile API
  slug: fcc-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-profile-api-openapi.yml
- filename: fcc-projection-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Projection API
  slug: fcc-projection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-projection-api-openapi.yml
- filename: fcc-datasets-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Datasets API
  slug: fcc-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-datasets-api-openapi.yml
- filename: fcc-filings-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Filings API
  slug: fcc-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-filings-api-openapi.yml
- filename: fcc-pirate-radio-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Pirate Radio API
  slug: fcc-pirate-radio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-pirate-radio-api-openapi.yml
- filename: fcc-proceedings-api-openapi.yml
  format: yaml
  label: FCC (Federal Communications Commission) Proceedings API
  slug: fcc-proceedings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcc/openapi/fcc-proceedings-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: FCC (Federal Communications Commission) Authentication
name_suffix: Authentication
oauth_flows: []
overview: FCC (Federal Communications Commission) secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: FCC (Federal Communications Commission)
provider_slug: fcc
scheme_count: 1
schemes:
- description: api.data.gov API key passed as a query parameter.
  in: query
  name: apiKey
  parameter: api_key
  sources:
  - openapi/fcc-filings-api-openapi.yml
  - openapi/fcc-proceedings-api-openapi.yml
  type: apiKey
slug: fcc-authentication
source_filename: fcc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: derived\nsource: openapi/fcc-filings-api-openapi.yml, openapi/fcc-proceedings-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - query\nschemes:\n- name: apiKey\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: api.data.gov API key passed as a query parameter.\n  sources:\n  - openapi/fcc-filings-api-openapi.yml\n  - openapi/fcc-proceedings-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/fcc/authentication/fcc-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Federal Government
- Telecommunications
- Radio
- Broadband
- Spectrum
- Licensing
- Regulatory
---
