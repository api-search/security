---
anonymous_access: false
api_key_in: []
api_specs:
- filename: senders-ai-campaigns-api-openapi.yml
  format: yaml
  label: Senders.ai Campaigns API
  slug: senders-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-campaigns-api-openapi.yml
- filename: senders-ai-leads-api-openapi.yml
  format: yaml
  label: Senders.ai Leads API
  slug: senders-ai-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-leads-api-openapi.yml
- filename: senders-ai-mailboxes-api-openapi.yml
  format: yaml
  label: Senders.ai Mailboxes API
  slug: senders-ai-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-mailboxes-api-openapi.yml
- filename: senders-ai-prospecting-api-openapi.yml
  format: yaml
  label: Senders.ai Prospecting API
  slug: senders-ai-prospecting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-prospecting-api-openapi.yml
- filename: senders-ai-prospects-api-openapi.yml
  format: yaml
  label: Senders.ai Prospects API
  slug: senders-ai-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-prospects-api-openapi.yml
- filename: senders-ai-replies-api-openapi.yml
  format: yaml
  label: Senders.ai Replies API
  slug: senders-ai-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-replies-api-openapi.yml
- filename: senders-ai-suppression-api-openapi.yml
  format: yaml
  label: Senders.ai Suppression API
  slug: senders-ai-suppression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-suppression-api-openapi.yml
- filename: senders-ai-webhooks-api-openapi.yml
  format: yaml
  label: Senders.ai Webhooks API
  slug: senders-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Senders.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Senders.ai secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Senders.ai
provider_slug: senders-ai
scheme_count: 1
schemes:
- description: Token from Settings > API (starts with snd_live_). Header only.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/senders-ai-openapi.json
  type: http
slug: senders-ai-authentication
source_filename: senders-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/senders-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Token from Settings > API (starts with snd_live_). Header only.\n  sources:\n  - openapi/senders-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/senders-ai/authentication/senders-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Marketing
- Artificial Intelligence
- Data
- Software-as-a-Service
- Go-To-Market
---
