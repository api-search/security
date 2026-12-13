---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ungovr-org-ai-laws-api-openapi.yml
  format: yaml
  label: UnGovr Ai Laws API
  slug: ungovr-org-ai-laws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-ai-laws-api-openapi.yml
- filename: ungovr-org-cgj-api-openapi.yml
  format: yaml
  label: UnGovr Cgj API
  slug: ungovr-org-cgj-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-cgj-api-openapi.yml
- filename: ungovr-org-crosswalk-api-openapi.yml
  format: yaml
  label: UnGovr Crosswalk API
  slug: ungovr-org-crosswalk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-crosswalk-api-openapi.yml
- filename: ungovr-org-entities-api-openapi.yml
  format: yaml
  label: UnGovr Entities API
  slug: ungovr-org-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-entities-api-openapi.yml
- filename: ungovr-org-laws-api-openapi.yml
  format: yaml
  label: UnGovr Laws API
  slug: ungovr-org-laws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-laws-api-openapi.yml
- filename: ungovr-org-meta-api-openapi.yml
  format: yaml
  label: UnGovr Meta API
  slug: ungovr-org-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-meta-api-openapi.yml
- filename: ungovr-org-names-api-openapi.yml
  format: yaml
  label: UnGovr Names API
  slug: ungovr-org-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-names-api-openapi.yml
- filename: ungovr-org-products-api-openapi.yml
  format: yaml
  label: UnGovr Products API
  slug: ungovr-org-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-products-api-openapi.yml
- filename: ungovr-org-products-json-api-openapi.yml
  format: yaml
  label: UnGovr Products.json API
  slug: ungovr-org-products-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-products-json-api-openapi.yml
- filename: ungovr-org-request-api-openapi.yml
  format: yaml
  label: UnGovr Request API
  slug: ungovr-org-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-request-api-openapi.yml
- filename: ungovr-org-schema-api-openapi.yml
  format: yaml
  label: UnGovr Schema API
  slug: ungovr-org-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ungovr-org/openapi/ungovr-org-schema-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: UnGovr Authentication
name_suffix: Authentication
oauth_flows: []
overview: UnGovr secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: UnGovr
provider_slug: ungovr-org
scheme_count: 1
schemes:
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/ungovr-org-openapi.yaml
  type: apiKey
slug: ungovr-org-authentication
source_filename: ungovr-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/ungovr-org-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/ungovr-org-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/ungovr-org/authentication/ungovr-org-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Non-Profit
- Civic Tech
- Open Data
- Transparency
---
