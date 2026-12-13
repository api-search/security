---
anonymous_access: false
api_key_in: []
api_specs:
- filename: uphealth-us-sandbox-api-openapi.yml
  format: yaml
  label: Uphealth Sandbox API
  slug: uphealth-us-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uphealth-us/openapi/uphealth-us-sandbox-api-openapi.yml
- filename: uphealth-us-streams-api-openapi.yml
  format: yaml
  label: Uphealth Streams API
  slug: uphealth-us-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uphealth-us/openapi/uphealth-us-streams-api-openapi.yml
- filename: uphealth-us-templates-api-openapi.yml
  format: yaml
  label: Uphealth Templates API
  slug: uphealth-us-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uphealth-us/openapi/uphealth-us-templates-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Uphealth Authentication
name_suffix: Authentication
oauth_flows: []
overview: Uphealth secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Uphealth
provider_slug: uphealth-us
scheme_count: 1
schemes:
- bearerFormat: Uphealth API key
  description: "HTTP Bearer authentication. Send your Uphealth API key in the\n`Authorization` header: `Authorization: Bearer up_sandbox_…` (Discovery\nsandbox) or `Authorization: Bearer up_live_…` (paid tiers).\n\nEach key carries a set of scopes. The five scopes are:\n  - `stream:create` — create a stream (POST /streams)\n  - `stream:cue` — advance a stream (POST /streams/{id}/cue)\n  - `stream:read` — read a stream ("
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/uphealth-us-openapi.json
  type: http
slug: uphealth-us-authentication
source_filename: uphealth-us-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/uphealth-us-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Uphealth API key\n  description: |-\n    HTTP Bearer authentication. Send your Uphealth API key in the\n    `Authorization` header: `Authorization: Bearer up_sandbox_…` (Discovery\n    sandbox) or `Authorization: Bearer up_live_…` (paid tiers).\n\n    Each key carries a set of scopes. The five scopes are:\n      - `stream:create` — create a stream (POST /streams)\n      - `stream:cue` — advance a stream (POST /streams/{id}/cue)\n      - `stream:read` — read a stream (\n  sources:\n  - openapi/uphealth-us-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/uphealth-us/authentication/uphealth-us-authentication.yml
summary_line: http · 1 scheme
tags:
- Health
- Messaging
- Federal Data
- Healthcare
---
