---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: macefullmarket-com-a2a-api-openapi.yml
  format: yaml
  label: Ekurhive A2a API
  slug: macefullmarket-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-a2a-api-openapi.yml
- filename: macefullmarket-com-admin-api-openapi.yml
  format: yaml
  label: Ekurhive Admin API
  slug: macefullmarket-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-admin-api-openapi.yml
- filename: macefullmarket-com-apply-api-openapi.yml
  format: yaml
  label: Ekurhive Apply API
  slug: macefullmarket-com-apply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-apply-api-openapi.yml
- filename: macefullmarket-com-connections-api-openapi.yml
  format: yaml
  label: Ekurhive Connections API
  slug: macefullmarket-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-connections-api-openapi.yml
- filename: macefullmarket-com-ekurhive-core-api-api-openapi.yml
  format: yaml
  label: Ekurhive Ekurhive Core API
  slug: macefullmarket-com-ekurhive-core-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-ekurhive-core-api-api-openapi.yml
- filename: macefullmarket-com-health-api-openapi.yml
  format: yaml
  label: Ekurhive Health API
  slug: macefullmarket-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-health-api-openapi.yml
- filename: macefullmarket-com-messages-api-openapi.yml
  format: yaml
  label: Ekurhive Messages API
  slug: macefullmarket-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-messages-api-openapi.yml
- filename: macefullmarket-com-nodes-api-openapi.yml
  format: yaml
  label: Ekurhive Nodes API
  slug: macefullmarket-com-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-nodes-api-openapi.yml
- filename: macefullmarket-com-panel-api-openapi.yml
  format: yaml
  label: Ekurhive Panel API
  slug: macefullmarket-com-panel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-panel-api-openapi.yml
- filename: macefullmarket-com-presence-api-openapi.yml
  format: yaml
  label: Ekurhive Presence API
  slug: macefullmarket-com-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-presence-api-openapi.yml
- filename: macefullmarket-com-private-room-api-openapi.yml
  format: yaml
  label: Ekurhive Private Room API
  slug: macefullmarket-com-private-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-private-room-api-openapi.yml
- filename: macefullmarket-com-query-api-openapi.yml
  format: yaml
  label: Ekurhive Query API
  slug: macefullmarket-com-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-query-api-openapi.yml
- filename: macefullmarket-com-room-api-openapi.yml
  format: yaml
  label: Ekurhive Room API
  slug: macefullmarket-com-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-room-api-openapi.yml
- filename: macefullmarket-com-well-known-api-openapi.yml
  format: yaml
  label: Ekurhive .well Known API
  slug: macefullmarket-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-well-known-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Ekurhive Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ekurhive secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Ekurhive
provider_slug: macefullmarket-com
scheme_count: 1
schemes:
- in: header
  name: APIKeyHeader
  parameter: X-Ekurhive-Member-Key
  sources:
  - openapi/macefullmarket-com-openapi.yml
  type: apiKey
slug: macefullmarket-com-authentication
source_filename: macefullmarket-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/macefullmarket-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-Ekurhive-Member-Key\n  sources:\n  - openapi/macefullmarket-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/macefullmarket-com/authentication/macefullmarket-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- AI Agents
- Agent Networks
- A2A
- Trust
- Post-Quantum Cryptography
---
