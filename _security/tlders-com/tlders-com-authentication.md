---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: tlders-com-account-api-openapi.yml
  format: yaml
  label: TLDers Account API
  slug: tlders-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-account-api-openapi.yml
- filename: tlders-com-availability-api-openapi.yml
  format: yaml
  label: TLDers Availability API
  slug: tlders-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-availability-api-openapi.yml
- filename: tlders-com-bulk-api-openapi.yml
  format: yaml
  label: TLDers Bulk API
  slug: tlders-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-bulk-api-openapi.yml
- filename: tlders-com-domains-api-openapi.yml
  format: yaml
  label: TLDers Domains API
  slug: tlders-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-domains-api-openapi.yml
- filename: tlders-com-promos-api-openapi.yml
  format: yaml
  label: TLDers Promos API
  slug: tlders-com-promos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-promos-api-openapi.yml
- filename: tlders-com-registrars-api-openapi.yml
  format: yaml
  label: TLDers Registrars API
  slug: tlders-com-registrars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-registrars-api-openapi.yml
- filename: tlders-com-tlds-api-openapi.yml
  format: yaml
  label: TLDers TLDs API
  slug: tlders-com-tlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tlders-com/openapi/tlders-com-tlds-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: TLDers Authentication
name_suffix: Authentication
oauth_flows: []
overview: TLDers secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: TLDers
provider_slug: tlders-com
scheme_count: 2
schemes:
- description: API key from tlders.com/account/api
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/tlders-com-openapi.json
  type: http
- in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/tlders-com-openapi.json
  type: apiKey
slug: tlders-com-authentication
source_filename: tlders-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/tlders-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key from tlders.com/account/api\n  sources:\n  - openapi/tlders-com-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/tlders-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tlders-com/authentication/tlders-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Domain
- Pricing
- Comparison
- TLD
---
