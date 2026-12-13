---
anonymous_access: false
api_key_in: []
api_specs:
- filename: passalong-dev-board-api-openapi.yml
  format: yaml
  label: Passalong Board API
  slug: passalong-dev-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-board-api-openapi.yml
- filename: passalong-dev-log-api-openapi.yml
  format: yaml
  label: Passalong Log API
  slug: passalong-dev-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-log-api-openapi.yml
- filename: passalong-dev-me-api-openapi.yml
  format: yaml
  label: Passalong Me API
  slug: passalong-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-me-api-openapi.yml
- filename: passalong-dev-projects-api-openapi.yml
  format: yaml
  label: Passalong Projects API
  slug: passalong-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-projects-api-openapi.yml
- filename: passalong-dev-shots-api-openapi.yml
  format: yaml
  label: Passalong Shots API
  slug: passalong-dev-shots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-shots-api-openapi.yml
- filename: passalong-dev-take-api-openapi.yml
  format: yaml
  label: Passalong Take API
  slug: passalong-dev-take-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-take-api-openapi.yml
- filename: passalong-dev-tasks-api-openapi.yml
  format: yaml
  label: Passalong Tasks API
  slug: passalong-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-tasks-api-openapi.yml
- filename: passalong-dev-uploads-api-openapi.yml
  format: yaml
  label: Passalong Uploads API
  slug: passalong-dev-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-uploads-api-openapi.yml
- filename: passalong-dev-w-api-openapi.yml
  format: yaml
  label: Passalong W API
  slug: passalong-dev-w-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-w-api-openapi.yml
- filename: passalong-dev-work-api-openapi.yml
  format: yaml
  label: Passalong Work API
  slug: passalong-dev-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-work-api-openapi.yml
- filename: passalong-dev-working-api-openapi.yml
  format: yaml
  label: Passalong Working API
  slug: passalong-dev-working-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-working-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Passalong Authentication
name_suffix: Authentication
oauth_flows: []
overview: Passalong secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Passalong
provider_slug: passalong-dev
scheme_count: 1
schemes:
- description: An API token, minted in the hub under Settings.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/passalong-dev-openapi.json
  type: http
slug: passalong-dev-authentication
source_filename: passalong-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/passalong-dev-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An API token, minted in the hub under Settings.\n  sources:\n  - openapi/passalong-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/passalong-dev/authentication/passalong-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Collaboration
- Productivity
- Agents
- Platform
---
