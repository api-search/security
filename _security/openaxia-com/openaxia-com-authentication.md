---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: openaxia-com-applications-api-openapi.yml
  format: yaml
  label: OpenAxia Applications API
  slug: openaxia-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-applications-api-openapi.yml
- filename: openaxia-com-certifications-api-openapi.yml
  format: yaml
  label: OpenAxia Certifications API
  slug: openaxia-com-certifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-certifications-api-openapi.yml
- filename: openaxia-com-changes-api-openapi.yml
  format: yaml
  label: OpenAxia Changes API
  slug: openaxia-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-changes-api-openapi.yml
- filename: openaxia-com-companies-api-openapi.yml
  format: yaml
  label: OpenAxia Companies API
  slug: openaxia-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-companies-api-openapi.yml
- filename: openaxia-com-compare-api-openapi.yml
  format: yaml
  label: OpenAxia Compare API
  slug: openaxia-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-compare-api-openapi.yml
- filename: openaxia-com-events-api-openapi.yml
  format: yaml
  label: OpenAxia Events API
  slug: openaxia-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-events-api-openapi.yml
- filename: openaxia-com-products-api-openapi.yml
  format: yaml
  label: OpenAxia Products API
  slug: openaxia-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-products-api-openapi.yml
- filename: openaxia-com-replacements-api-openapi.yml
  format: yaml
  label: OpenAxia Replacements API
  slug: openaxia-com-replacements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-replacements-api-openapi.yml
- filename: openaxia-com-series-api-openapi.yml
  format: yaml
  label: OpenAxia Series API
  slug: openaxia-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-series-api-openapi.yml
- filename: openaxia-com-signals-api-openapi.yml
  format: yaml
  label: OpenAxia Signals API
  slug: openaxia-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-signals-api-openapi.yml
- filename: openaxia-com-spec-templates-api-openapi.yml
  format: yaml
  label: OpenAxia Spec Templates API
  slug: openaxia-com-spec-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-spec-templates-api-openapi.yml
- filename: openaxia-com-openaxia-public-api-api-openapi.yml
  format: yaml
  label: OpenAxia OpenAxia Public API
  slug: openaxia-com-openaxia-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-openaxia-public-api-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: OpenAxia Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenAxia secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: OpenAxia
provider_slug: openaxia-com
scheme_count: 2
schemes:
- description: 'API key (oax_…). Optional: without a key the anonymous per-IP quota applies.'
  in: header
  name: ApiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/openaxia-com-openapi.json
  type: apiKey
- description: 'The same API key sent as "Authorization: Bearer <key>".'
  name: BearerKey
  scheme: bearer
  sources:
  - openapi/openaxia-com-openapi.json
  type: http
slug: openaxia-com-authentication
source_filename: openaxia-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/openaxia-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'API key (oax_…). Optional: without a key the anonymous per-IP quota applies.'\n  sources:\n  - openapi/openaxia-com-openapi.json\n- name: BearerKey\n  type: http\n  scheme: bearer\n  description: 'The same API key sent as \"Authorization: Bearer <key>\".'\n  sources:\n  - openapi/openaxia-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/openaxia-com/authentication/openaxia-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Motors
- Automation
- Data API
- Smart Home
---
