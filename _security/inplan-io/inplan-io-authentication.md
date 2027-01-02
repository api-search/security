---
anonymous_access: false
api_key_in: []
api_specs:
- filename: inplan-io-check-api-openapi.yml
  format: yaml
  label: InPlan Check API
  slug: inplan-io-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-check-api-openapi.yml
- filename: inplan-io-coverage-api-openapi.yml
  format: yaml
  label: InPlan Coverage API
  slug: inplan-io-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-coverage-api-openapi.yml
- filename: inplan-io-plans-api-openapi.yml
  format: yaml
  label: InPlan Plans API
  slug: inplan-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-plans-api-openapi.yml
- filename: inplan-io-providers-api-openapi.yml
  format: yaml
  label: InPlan Providers API
  slug: inplan-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-providers-api-openapi.yml
- filename: inplan-io-status-api-openapi.yml
  format: yaml
  label: InPlan Status API
  slug: inplan-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inplan-io/openapi/inplan-io-status-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: InPlan Authentication
name_suffix: Authentication
oauth_flows: []
overview: InPlan secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: InPlan
provider_slug: inplan-io
scheme_count: 1
schemes:
- bearerFormat: ip_live_<40 chars>
  description: 'Send `Authorization: Bearer ip_live_...`.'
  failure: 401 unauthorized with a WWW-Authenticate header
  header: Authorization
  in: header
  key_format: A key is `ip_live_` followed by 40 letters and digits.
  name: bearer
  rotation: Create the new key, deploy it, then revoke the old key. A revoked key answers 401 unauthorized within a minute.
  scheme: bearer
  sources:
  - openapi/inplan-io-openapi.yml
  - https://inplan.io/docs/authentication.md
  storage: Only a hash of the full key is stored; it is shown once at creation.
  type: http
  unauthenticated_endpoints:
  - /v1/status
slug: inplan-io-authentication
source_filename: inplan-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://inplan.io/docs/authentication.md\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: ip_live_<40 chars>\n  description: 'Send `Authorization: Bearer ip_live_...`.'\n  sources:\n  - openapi/inplan-io-openapi.yml\n  - https://inplan.io/docs/authentication.md\n  in: header\n  header: Authorization\n  key_format: A key is `ip_live_` followed by 40 letters and digits.\n  storage: Only a hash of the full key is stored; it is shown once at creation.\n  unauthenticated_endpoints:\n  - /v1/status\n  failure: 401 unauthorized with a WWW-Authenticate header\n  rotation: Create the new key, deploy it, then revoke the old key. A revoked key answers 401 unauthorized within a minute.\ndocs: https://inplan.io/docs/authentication\noauth: false\napplies_to:\n- REST API https://api.inplan.io\n- MCP server https://api.inplan.io/mcp (tools/list without a key)\n"
source_yaml_url: https://artifacts.apis.io/inplan-io/authentication/inplan-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Healthcare
- Health Insurance
- Provider Networks
- Health Plans
- Medicare Advantage
- NPI
- MCP
---
