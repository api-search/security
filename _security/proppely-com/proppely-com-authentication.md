---
anonymous_access: false
api_key_in: []
api_specs:
- filename: proppely-com-accounting-api-openapi.yml
  format: yaml
  label: Proppely Accounting API
  slug: proppely-com-accounting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-accounting-api-openapi.yml
- filename: proppely-com-applications-api-openapi.yml
  format: yaml
  label: Proppely Applications API
  slug: proppely-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-applications-api-openapi.yml
- filename: proppely-com-association-api-openapi.yml
  format: yaml
  label: Proppely Association API
  slug: proppely-com-association-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-association-api-openapi.yml
- filename: proppely-com-banking-api-openapi.yml
  format: yaml
  label: Proppely Banking API
  slug: proppely-com-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-banking-api-openapi.yml
- filename: proppely-com-basics-api-openapi.yml
  format: yaml
  label: Proppely Basics API
  slug: proppely-com-basics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-basics-api-openapi.yml
- filename: proppely-com-communications-api-openapi.yml
  format: yaml
  label: Proppely Communications API
  slug: proppely-com-communications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-communications-api-openapi.yml
- filename: proppely-com-documents-api-openapi.yml
  format: yaml
  label: Proppely Documents API
  slug: proppely-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-documents-api-openapi.yml
- filename: proppely-com-events-api-openapi.yml
  format: yaml
  label: Proppely Events API
  slug: proppely-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-events-api-openapi.yml
- filename: proppely-com-leasing-api-openapi.yml
  format: yaml
  label: Proppely Leasing API
  slug: proppely-com-leasing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-leasing-api-openapi.yml
- filename: proppely-com-maintenance-api-openapi.yml
  format: yaml
  label: Proppely Maintenance API
  slug: proppely-com-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-maintenance-api-openapi.yml
- filename: proppely-com-marketing-api-openapi.yml
  format: yaml
  label: Proppely Marketing API
  slug: proppely-com-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-marketing-api-openapi.yml
- filename: proppely-com-properties-api-openapi.yml
  format: yaml
  label: Proppely Properties API
  slug: proppely-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-properties-api-openapi.yml
- filename: proppely-com-reports-api-openapi.yml
  format: yaml
  label: Proppely Reports API
  slug: proppely-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-reports-api-openapi.yml
- filename: proppely-com-residents-api-openapi.yml
  format: yaml
  label: Proppely Residents API
  slug: proppely-com-residents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-residents-api-openapi.yml
- filename: proppely-com-screening-api-openapi.yml
  format: yaml
  label: Proppely Screening API
  slug: proppely-com-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-screening-api-openapi.yml
- filename: proppely-com-tax-api-openapi.yml
  format: yaml
  label: Proppely Tax API
  slug: proppely-com-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-tax-api-openapi.yml
- filename: proppely-com-vendors-api-openapi.yml
  format: yaml
  label: Proppely Vendors API
  slug: proppely-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-vendors-api-openapi.yml
- filename: proppely-com-webhooks-api-openapi.yml
  format: yaml
  label: Proppely Webhooks API
  slug: proppely-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-webhooks-api-openapi.yml
- filename: proppely-com-workspace-api-openapi.yml
  format: yaml
  label: Proppely Workspace API
  slug: proppely-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proppely-com/openapi/proppely-com-workspace-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Proppely Authentication
name_suffix: Authentication
oauth_flows: []
overview: Proppely secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Proppely
provider_slug: proppely-com
scheme_count: 1
schemes:
- bearerFormat: ppy_live_…
  description: 'A personal API key from Settings → Integrations → API keys, sent as "Authorization: Bearer ppy_live_…".'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/proppely-com-openapi.json
  type: http
slug: proppely-com-authentication
source_filename: proppely-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/proppely-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: ppy_live_…\n  description: 'A personal API key from Settings → Integrations → API keys, sent as \"Authorization:\n    Bearer ppy_live_…\".'\n  sources:\n  - openapi/proppely-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/proppely-com/authentication/proppely-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Property Management
- Artificial Intelligence
- Software-as-a-Service
- Real Estate
- Automation
---
