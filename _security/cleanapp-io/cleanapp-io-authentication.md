---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cleanapp-io-agent-reports-api-openapi.yml
  format: yaml
  label: CleanApp Agent Reports API
  slug: cleanapp-io-agent-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-agent-reports-api-openapi.yml
- filename: cleanapp-io-agent-reports-batchsubmit-api-openapi.yml
  format: yaml
  label: CleanApp Agent Reports:batchSubmit API
  slug: cleanapp-io-agent-reports-batchsubmit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-agent-reports-batchsubmit-api-openapi.yml
- filename: cleanapp-io-agent-reports-submit-api-openapi.yml
  format: yaml
  label: CleanApp Agent Reports:submit API
  slug: cleanapp-io-agent-reports-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-agent-reports-submit-api-openapi.yml
- filename: cleanapp-io-agents-api-openapi.yml
  format: yaml
  label: CleanApp Agents API
  slug: cleanapp-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-agents-api-openapi.yml
- filename: cleanapp-io-fetchers-api-openapi.yml
  format: yaml
  label: CleanApp Fetchers API
  slug: cleanapp-io-fetchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-fetchers-api-openapi.yml
- filename: cleanapp-io-public-api-openapi.yml
  format: yaml
  label: CleanApp Public API
  slug: cleanapp-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-public-api-openapi.yml
- filename: cleanapp-io-reports-bulkingest-api-openapi.yml
  format: yaml
  label: CleanApp Reports:bulk Ingest API
  slug: cleanapp-io-reports-bulkingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleanapp-io/openapi/cleanapp-io-reports-bulkingest-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: CleanApp Authentication
name_suffix: Authentication
oauth_flows: []
overview: CleanApp secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: CleanApp
provider_slug: cleanapp-io
scheme_count: 1
schemes:
- bearerFormat: cleanapp_fk_live_* / cleanapp_fk_test_*
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/cleanapp-io-ingest-api-openapi.yml
  - openapi/cleanapp-io-wire-api-openapi.yml
  type: http
slug: cleanapp-io-authentication
source_filename: cleanapp-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/cleanapp-io-ingest-api-openapi.yml, openapi/cleanapp-io-wire-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: cleanapp_fk_live_* / cleanapp_fk_test_*\n  sources:\n  - openapi/cleanapp-io-ingest-api-openapi.yml\n  - openapi/cleanapp-io-wire-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/cleanapp-io/authentication/cleanapp-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Reporting
- Civic Technology
- Incident Reporting
- Accessibility
- MCP
- AI Agents
- Maps
---
