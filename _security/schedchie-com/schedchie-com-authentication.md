---
anonymous_access: false
api_key_in: []
api_specs:
- filename: schedchie-com-analytics-api-openapi.yml
  format: yaml
  label: Schedchie Analytics API
  slug: schedchie-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-analytics-api-openapi.yml
- filename: schedchie-com-approvals-api-openapi.yml
  format: yaml
  label: Schedchie Approvals API
  slug: schedchie-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-approvals-api-openapi.yml
- filename: schedchie-com-media-api-openapi.yml
  format: yaml
  label: Schedchie Media API
  slug: schedchie-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-media-api-openapi.yml
- filename: schedchie-com-members-api-openapi.yml
  format: yaml
  label: Schedchie Members API
  slug: schedchie-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-members-api-openapi.yml
- filename: schedchie-com-notes-api-openapi.yml
  format: yaml
  label: Schedchie Notes API
  slug: schedchie-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-notes-api-openapi.yml
- filename: schedchie-com-posts-api-openapi.yml
  format: yaml
  label: Schedchie Posts API
  slug: schedchie-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-posts-api-openapi.yml
- filename: schedchie-com-workspace-api-openapi.yml
  format: yaml
  label: Schedchie Workspace API
  slug: schedchie-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedchie-com/openapi/schedchie-com-workspace-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Schedchie Authentication
name_suffix: Authentication
oauth_flows: []
overview: Schedchie secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Schedchie
provider_slug: schedchie-com
scheme_count: 1
schemes:
- bearerFormat: schedchie_api_ followed by 64 hex characters
  description: 'An API key from the Schedchie dashboard (AI assistants). Keys exist on

    Ultra and Ultra+, after the first paid invoice; at most 5 active keys

    per workspace (Ultra+: 10). Each key is granted permission groups

    (`posts`, `media`, `analytics`, `team`, `library`, each read and write

    or read only) and acts only in its own workspace.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/schedchie-com-openapi.json
  type: http
slug: schedchie-com-authentication
source_filename: schedchie-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/schedchie-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: schedchie_api_ followed by 64 hex characters\n  description: |-\n    An API key from the Schedchie dashboard (AI assistants). Keys exist on\n    Ultra and Ultra+, after the first paid invoice; at most 5 active keys\n    per workspace (Ultra+: 10). Each key is granted permission groups\n    (`posts`, `media`, `analytics`, `team`, `library`, each read and write\n    or read only) and acts only in its own workspace.\n  sources:\n  - openapi/schedchie-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/schedchie-com/authentication/schedchie-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Social Media
- Scheduling
- Software-as-a-Service
- Marketing
- Automation
---
