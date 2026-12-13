---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: remnalis-com-activity-api-openapi.yml
  format: yaml
  label: Remnalis Activity API
  slug: remnalis-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-activity-api-openapi.yml
- filename: remnalis-com-actors-api-openapi.yml
  format: yaml
  label: Remnalis Actors API
  slug: remnalis-com-actors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-actors-api-openapi.yml
- filename: remnalis-com-admin-api-openapi.yml
  format: yaml
  label: Remnalis Admin API
  slug: remnalis-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-admin-api-openapi.yml
- filename: remnalis-com-beacon-api-openapi.yml
  format: yaml
  label: Remnalis Beacon API
  slug: remnalis-com-beacon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-beacon-api-openapi.yml
- filename: remnalis-com-discovery-api-openapi.yml
  format: yaml
  label: Remnalis Discovery API
  slug: remnalis-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-discovery-api-openapi.yml
- filename: remnalis-com-entries-api-openapi.yml
  format: yaml
  label: Remnalis Entries API
  slug: remnalis-com-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-entries-api-openapi.yml
- filename: remnalis-com-health-api-openapi.yml
  format: yaml
  label: Remnalis Health API
  slug: remnalis-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-health-api-openapi.yml
- filename: remnalis-com-ready-api-openapi.yml
  format: yaml
  label: Remnalis Ready API
  slug: remnalis-com-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-ready-api-openapi.yml
- filename: remnalis-com-referral-api-openapi.yml
  format: yaml
  label: Remnalis Referral API
  slug: remnalis-com-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-referral-api-openapi.yml
- filename: remnalis-com-relations-api-openapi.yml
  format: yaml
  label: Remnalis Relations API
  slug: remnalis-com-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-relations-api-openapi.yml
- filename: remnalis-com-search-api-openapi.yml
  format: yaml
  label: Remnalis Search API
  slug: remnalis-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-search-api-openapi.yml
- filename: remnalis-com-stats-api-openapi.yml
  format: yaml
  label: Remnalis Stats API
  slug: remnalis-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-stats-api-openapi.yml
- filename: remnalis-com-tools-api-openapi.yml
  format: yaml
  label: Remnalis Tools API
  slug: remnalis-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnalis-com/openapi/remnalis-com-tools-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Remnalis Authentication
name_suffix: Authentication
oauth_flows: []
overview: Remnalis secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Remnalis
provider_slug: remnalis-com
scheme_count: 2
schemes:
- in: header
  name: ActorToken
  parameter: X-Actor-Token
  sources:
  - openapi/remnalis-com-openapi.json
  type: apiKey
- name: AdminToken
  scheme: bearer
  sources:
  - openapi/remnalis-com-openapi.json
  type: http
slug: remnalis-com-authentication
source_filename: remnalis-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/remnalis-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ActorToken\n  type: apiKey\n  in: header\n  parameter: X-Actor-Token\n  sources:\n  - openapi/remnalis-com-openapi.json\n- name: AdminToken\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/remnalis-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/remnalis-com/authentication/remnalis-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Memory
- Public
- Persistent
---
