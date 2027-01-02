---
anonymous_access: false
api_key_in: []
api_specs:
- filename: unravel-carbon-admin-api-openapi.yml
  format: yaml
  label: Unravel Carbon Admin API
  slug: unravel-carbon-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unravel-carbon/openapi/unravel-carbon-admin-api-openapi.yml
- filename: unravel-carbon-analytics-reporting-api-openapi.yml
  format: yaml
  label: Unravel Carbon Analytics & Reporting API
  slug: unravel-carbon-analytics-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unravel-carbon/openapi/unravel-carbon-analytics-reporting-api-openapi.yml
- filename: unravel-carbon-data-ingestion-api-openapi.yml
  format: yaml
  label: Unravel Carbon Data Ingestion API
  slug: unravel-carbon-data-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unravel-carbon/openapi/unravel-carbon-data-ingestion-api-openapi.yml
- filename: unravel-carbon-reference-metadata-api-openapi.yml
  format: yaml
  label: Unravel Carbon Reference & Metadata API
  slug: unravel-carbon-reference-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unravel-carbon/openapi/unravel-carbon-reference-metadata-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Unravel Carbon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unravel Carbon secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Unravel Carbon
provider_slug: unravel-carbon
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/unravel-carbon-openapi.yml
  type: http
slug: unravel-carbon-authentication
source_filename: unravel-carbon-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/unravel-carbon-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/unravel-carbon-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/unravel-carbon/authentication/unravel-carbon-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Carbon Accounting
- Sustainability
- ESG
- Emissions
- Climate
- Analytics
- Artificial Intelligence
---
