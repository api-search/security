---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: coram-ai-alerts-api-openapi.yml
  format: yaml
  label: Coram Ai Alerts API
  slug: coram-ai-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-alerts-api-openapi.yml
- filename: coram-ai-camera-groups-api-openapi.yml
  format: yaml
  label: Coram Ai Camera Groups API
  slug: coram-ai-camera-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-camera-groups-api-openapi.yml
- filename: coram-ai-cameras-api-openapi.yml
  format: yaml
  label: Coram Ai Cameras API
  slug: coram-ai-cameras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-cameras-api-openapi.yml
- filename: coram-ai-doors-api-openapi.yml
  format: yaml
  label: Coram Ai Doors API
  slug: coram-ai-doors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-doors-api-openapi.yml
- filename: coram-ai-events-api-openapi.yml
  format: yaml
  label: Coram Ai Events API
  slug: coram-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-events-api-openapi.yml
- filename: coram-ai-locations-api-openapi.yml
  format: yaml
  label: Coram Ai Locations API
  slug: coram-ai-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-locations-api-openapi.yml
- filename: coram-ai-nvrs-api-openapi.yml
  format: yaml
  label: Coram Ai Nvrs API
  slug: coram-ai-nvrs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-nvrs-api-openapi.yml
- filename: coram-ai-reunification-api-openapi.yml
  format: yaml
  label: Coram Ai Reunification API
  slug: coram-ai-reunification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-reunification-api-openapi.yml
- filename: coram-ai-credentials-api-openapi.yml
  format: yaml
  label: Coram Ai Credentials API
  slug: coram-ai-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-credentials-api-openapi.yml
- filename: coram-ai-permissions-api-openapi.yml
  format: yaml
  label: Coram Ai Permissions API
  slug: coram-ai-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-permissions-api-openapi.yml
- filename: coram-ai-archives-api-openapi.yml
  format: yaml
  label: Coram Ai Archives API
  slug: coram-ai-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-archives-api-openapi.yml
- filename: coram-ai-downloads-api-openapi.yml
  format: yaml
  label: Coram Ai Downloads API
  slug: coram-ai-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-downloads-api-openapi.yml
- filename: coram-ai-face-profiles-api-openapi.yml
  format: yaml
  label: Coram Ai Face Profiles API
  slug: coram-ai-face-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-face-profiles-api-openapi.yml
- filename: coram-ai-webhooks-api-openapi.yml
  format: yaml
  label: Coram Ai Webhooks API
  slug: coram-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Coram AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Coram AI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Coram AI
provider_slug: coram-ai
scheme_count: 1
schemes:
- in: header
  name: X-Auth-Token
  parameter: X-Auth-Token
  sources:
  - openapi/coram-ai-openapi-original.json
  type: apiKey
slug: coram-ai-authentication
source_filename: coram-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-18'\nmethod: derived\nsource: openapi/coram-ai-openapi-original.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: X-Auth-Token\n  type: apiKey\n  in: header\n  parameter: X-Auth-Token\n  sources:\n  - openapi/coram-ai-openapi-original.json\n"
source_yaml_url: https://artifacts.apis.io/coram-ai/authentication/coram-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Physical Security
- Video Surveillance
- Access Control
- Artificial Intelligence
- Security Cameras
- Emergency Management
- Computer Vision
---
