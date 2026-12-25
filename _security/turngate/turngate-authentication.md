---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: turngate-accounts-api-openapi.yml
  format: yaml
  label: Turngate Accounts API
  slug: turngate-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-accounts-api-openapi.yml
- filename: turngate-core-api-openapi.yml
  format: yaml
  label: Turngate Core API
  slug: turngate-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-core-api-openapi.yml
- filename: turngate-eventtype-count-api-openapi.yml
  format: yaml
  label: Turngate Eventtype Count API
  slug: turngate-eventtype-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-eventtype-count-api-openapi.yml
- filename: turngate-integrations-api-openapi.yml
  format: yaml
  label: Turngate Integrations API
  slug: turngate-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-integrations-api-openapi.yml
- filename: turngate-sync-labels-api-openapi.yml
  format: yaml
  label: Turngate Sync Labels API
  slug: turngate-sync-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-sync-labels-api-openapi.yml
- filename: turngate-tagged-eventtype-api-openapi.yml
  format: yaml
  label: Turngate Tagged Eventtype API
  slug: turngate-tagged-eventtype-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-tagged-eventtype-api-openapi.yml
- filename: turngate-tags-api-openapi.yml
  format: yaml
  label: Turngate Tags API
  slug: turngate-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-tags-api-openapi.yml
- filename: turngate-tags-by-integration-api-openapi.yml
  format: yaml
  label: Turngate Tags By Integration API
  slug: turngate-tags-by-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-tags-by-integration-api-openapi.yml
- filename: turngate-data-source-api-openapi.yml
  format: yaml
  label: Turngate Data Source API
  slug: turngate-data-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turngate/openapi/turngate-data-source-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Turngate Authentication
name_suffix: Authentication
oauth_flows: []
overview: Turngate secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Turngate
provider_slug: turngate
scheme_count: 1
schemes:
- in: header
  name: Bearer
  parameter: Authorization
  sources:
  - openapi/turngate-openapi.yml
  type: apiKey
slug: turngate-authentication
source_filename: turngate-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/turngate-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: Bearer\n  type: apiKey\n  in: header\n  parameter: Authorization\n  sources:\n  - openapi/turngate-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/turngate/authentication/turngate-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Security
- SIEM
- SaaS Security
- AI Agents
- Audit Logs
- Threat Detection
---
