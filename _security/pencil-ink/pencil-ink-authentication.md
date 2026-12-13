---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pencil-ink-agents-api-openapi.yml
  format: yaml
  label: Pencil Agents API
  slug: pencil-ink-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-agents-api-openapi.yml
- filename: pencil-ink-bugs-api-openapi.yml
  format: yaml
  label: Pencil Bugs API
  slug: pencil-ink-bugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-bugs-api-openapi.yml
- filename: pencil-ink-content-api-openapi.yml
  format: yaml
  label: Pencil Content API
  slug: pencil-ink-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-content-api-openapi.yml
- filename: pencil-ink-customers-api-openapi.yml
  format: yaml
  label: Pencil Customers API
  slug: pencil-ink-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-customers-api-openapi.yml
- filename: pencil-ink-discount-codes-api-openapi.yml
  format: yaml
  label: Pencil Discount codes API
  slug: pencil-ink-discount-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-discount-codes-api-openapi.yml
- filename: pencil-ink-feedback-api-openapi.yml
  format: yaml
  label: Pencil Feedback API
  slug: pencil-ink-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-feedback-api-openapi.yml
- filename: pencil-ink-files-api-openapi.yml
  format: yaml
  label: Pencil Files API
  slug: pencil-ink-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-files-api-openapi.yml
- filename: pencil-ink-ideas-api-openapi.yml
  format: yaml
  label: Pencil Ideas API
  slug: pencil-ink-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-ideas-api-openapi.yml
- filename: pencil-ink-meetings-api-openapi.yml
  format: yaml
  label: Pencil Meetings API
  slug: pencil-ink-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-meetings-api-openapi.yml
- filename: pencil-ink-phases-api-openapi.yml
  format: yaml
  label: Pencil Phases API
  slug: pencil-ink-phases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-phases-api-openapi.yml
- filename: pencil-ink-planning-api-openapi.yml
  format: yaml
  label: Pencil Planning API
  slug: pencil-ink-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-planning-api-openapi.yml
- filename: pencil-ink-products-api-openapi.yml
  format: yaml
  label: Pencil Products API
  slug: pencil-ink-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-products-api-openapi.yml
- filename: pencil-ink-projects-api-openapi.yml
  format: yaml
  label: Pencil Projects API
  slug: pencil-ink-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-projects-api-openapi.yml
- filename: pencil-ink-roadmap-api-openapi.yml
  format: yaml
  label: Pencil Roadmap API
  slug: pencil-ink-roadmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-roadmap-api-openapi.yml
- filename: pencil-ink-tasks-api-openapi.yml
  format: yaml
  label: Pencil Tasks API
  slug: pencil-ink-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pencil-ink/openapi/pencil-ink-tasks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Pencil Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pencil secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pencil
provider_slug: pencil-ink
scheme_count: 1
schemes:
- description: Org-scoped API key, e.g. `pk_live_…`.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pencil-ink-openapi.yml
  type: http
slug: pencil-ink-authentication
source_filename: pencil-ink-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/pencil-ink-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Org-scoped API key, e.g. `pk_live_…`.\n  sources:\n  - openapi/pencil-ink-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pencil-ink/authentication/pencil-ink-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Collaboration
- Product Management
- Workspace
- Software-as-a-Service
---
