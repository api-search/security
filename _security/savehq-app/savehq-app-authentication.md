---
anonymous_access: false
api_key_in: []
api_specs:
- filename: savehq-app-change-the-board-api-openapi.yml
  format: yaml
  label: SaveHQ Change the board API
  slug: savehq-app-change-the-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/savehq-app/openapi/savehq-app-change-the-board-api-openapi.yml
- filename: savehq-app-save-and-read-api-openapi.yml
  format: yaml
  label: SaveHQ Save and read API
  slug: savehq-app-save-and-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/savehq-app/openapi/savehq-app-save-and-read-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SaveHQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: SaveHQ secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SaveHQ
provider_slug: savehq-app
scheme_count: 1
schemes:
- description: A personal API key (shq_…, from SaveHQ Settings → AI & integrations) or an OAuth access token (see https://savehq.app/.well-known/oauth-protected-resource).
  name: bearer
  scheme: bearer
  sources:
  - openapi/savehq-app-openapi.json
  type: http
slug: savehq-app-authentication
source_filename: savehq-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/savehq-app-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A personal API key (shq_…, from SaveHQ Settings → AI & integrations) or an OAuth\n    access token (see https://savehq.app/.well-known/oauth-protected-resource).\n  sources:\n  - openapi/savehq-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/savehq-app/authentication/savehq-app-authentication.yml
summary_line: http · 1 scheme
tags:
- Bookmarking
- Artificial Intelligence
- Messaging
- Collaboration
- No‑download
---
