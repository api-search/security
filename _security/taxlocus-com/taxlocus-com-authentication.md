---
anonymous_access: false
api_key_in: []
api_specs:
- filename: taxlocus-com-change-history-api-openapi.yml
  format: yaml
  label: TaxLocus Change history API
  slug: taxlocus-com-change-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-change-history-api-openapi.yml
- filename: taxlocus-com-compliance-api-openapi.yml
  format: yaml
  label: TaxLocus Compliance API
  slug: taxlocus-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-compliance-api-openapi.yml
- filename: taxlocus-com-lookup-exceptions-api-openapi.yml
  format: yaml
  label: TaxLocus Lookup exceptions API
  slug: taxlocus-com-lookup-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-lookup-exceptions-api-openapi.yml
- filename: taxlocus-com-nexus-api-openapi.yml
  format: yaml
  label: TaxLocus Nexus API
  slug: taxlocus-com-nexus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-nexus-api-openapi.yml
- filename: taxlocus-com-public-api-openapi.yml
  format: yaml
  label: TaxLocus Public API
  slug: taxlocus-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-public-api-openapi.yml
- filename: taxlocus-com-rates-api-openapi.yml
  format: yaml
  label: TaxLocus Rates API
  slug: taxlocus-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-rates-api-openapi.yml
- filename: taxlocus-com-system-api-openapi.yml
  format: yaml
  label: TaxLocus System API
  slug: taxlocus-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-system-api-openapi.yml
- filename: taxlocus-com-webhooks-api-openapi.yml
  format: yaml
  label: TaxLocus Webhooks API
  slug: taxlocus-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-webhooks-api-openapi.yml
- filename: taxlocus-com-workpapers-api-openapi.yml
  format: yaml
  label: TaxLocus Workpapers API
  slug: taxlocus-com-workpapers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxlocus-com/openapi/taxlocus-com-workpapers-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TaxLocus Authentication
name_suffix: Authentication
oauth_flows: []
overview: TaxLocus secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TaxLocus
provider_slug: taxlocus-com
scheme_count: 1
schemes:
- description: 'TaxLocus API key, sent as `Authorization: Bearer <key>`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/taxlocus-com-openapi.json
  type: http
slug: taxlocus-com-authentication
source_filename: taxlocus-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/taxlocus-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'TaxLocus API key, sent as `Authorization: Bearer <key>`.'\n  sources:\n  - openapi/taxlocus-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/taxlocus-com/authentication/taxlocus-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Sales Tax
- nexus tracking
- Integration
- Open Data
---
