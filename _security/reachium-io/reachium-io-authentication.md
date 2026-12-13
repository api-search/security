---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reachium-io-actions-api-openapi.yml
  format: yaml
  label: Reachium Actions API
  slug: reachium-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-actions-api-openapi.yml
- filename: reachium-io-campaigns-api-openapi.yml
  format: yaml
  label: Reachium Campaigns API
  slug: reachium-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-campaigns-api-openapi.yml
- filename: reachium-io-conversations-api-openapi.yml
  format: yaml
  label: Reachium Conversations API
  slug: reachium-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-conversations-api-openapi.yml
- filename: reachium-io-leads-api-openapi.yml
  format: yaml
  label: Reachium Leads API
  slug: reachium-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-leads-api-openapi.yml
- filename: reachium-io-messages-api-openapi.yml
  format: yaml
  label: Reachium Messages API
  slug: reachium-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-messages-api-openapi.yml
- filename: reachium-io-meta-api-openapi.yml
  format: yaml
  label: Reachium Meta API
  slug: reachium-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-meta-api-openapi.yml
- filename: reachium-io-replies-api-openapi.yml
  format: yaml
  label: Reachium Replies API
  slug: reachium-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-replies-api-openapi.yml
- filename: reachium-io-webhooks-api-openapi.yml
  format: yaml
  label: Reachium Webhooks API
  slug: reachium-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Reachium Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reachium secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Reachium
provider_slug: reachium-io
scheme_count: 1
schemes:
- description: 'API keys are prefixed `rmcp_` and are issued per workspace with one or more scopes. Scopes form a strict hierarchy: launch ⊇ write ⊇ read; a key holding a higher scope satisfies any endpoint’s requirement at its level or below (read: list/get endpoints; write: mutations like webhook management; launch: sending outreach, e.g. POST /replies). Pass the raw key as the bearer token: `Authorization: Bea'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/reachium-io-openapi.yml
  type: http
slug: reachium-io-authentication
source_filename: reachium-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/reachium-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API keys are prefixed `rmcp_` and are issued per workspace with one or more\n    scopes. Scopes form a strict hierarchy: launch ⊇ write ⊇ read; a key holding a higher scope\n    satisfies any endpoint’s requirement at its level or below (read: list/get endpoints; write:\n    mutations like webhook management; launch: sending outreach, e.g. POST /replies). Pass the\n    raw key as the bearer token: `Authorization: Bea'\n  sources:\n  - openapi/reachium-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/reachium-io/authentication/reachium-io-authentication.yml
summary_line: http · 1 scheme
tags:
- B2B
- Software-as-a-Service
- LinkedIn
- Automation
- Outreach
---
