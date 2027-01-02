---
anonymous_access: false
api_key_in: []
api_specs:
- filename: evolc-com-accounts-api-openapi.yml
  format: yaml
  label: Evolc Accounts API
  slug: evolc-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-accounts-api-openapi.yml
- filename: evolc-com-companies-api-openapi.yml
  format: yaml
  label: Evolc Companies API
  slug: evolc-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-companies-api-openapi.yml
- filename: evolc-com-moves-api-openapi.yml
  format: yaml
  label: Evolc Moves API
  slug: evolc-com-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-moves-api-openapi.yml
- filename: evolc-com-searches-api-openapi.yml
  format: yaml
  label: Evolc Searches API
  slug: evolc-com-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-searches-api-openapi.yml
- filename: evolc-com-signals-api-openapi.yml
  format: yaml
  label: Evolc Signals API
  slug: evolc-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-signals-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Evolc Authentication
name_suffix: Authentication
oauth_flows: []
overview: Evolc secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Evolc
provider_slug: evolc-com
scheme_count: 1
schemes:
- description: API key `evk_…` from https://companies.evolc.com/api/keys.
  name: bearer
  scheme: bearer
  sources:
  - openapi/companies-evolc-openapi.json
  - openapi/jobs-evolc-openapi.json
  type: http
slug: evolc-com-authentication
source_filename: evolc-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: derived\nsource: openapi/companies-evolc-openapi.json, openapi/jobs-evolc-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: API key `evk_…` from https://companies.evolc.com/api/keys.\n  sources:\n  - openapi/companies-evolc-openapi.json\n  - openapi/jobs-evolc-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/evolc-com/authentication/evolc-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company Search
- B2B Sales
- Business Signals
- Hiring Data
- Funding Data
- Public Tenders
- API
- Plugins
---
