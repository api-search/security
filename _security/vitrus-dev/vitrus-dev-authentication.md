---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: vitrus-dev-account-api-openapi.yml
  format: yaml
  label: Vitrus Account API
  slug: vitrus-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitrus-dev/openapi/vitrus-dev-account-api-openapi.yml
- filename: vitrus-dev-analytics-api-openapi.yml
  format: yaml
  label: Vitrus Analytics API
  slug: vitrus-dev-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitrus-dev/openapi/vitrus-dev-analytics-api-openapi.yml
- filename: vitrus-dev-ingest-api-openapi.yml
  format: yaml
  label: Vitrus Ingest API
  slug: vitrus-dev-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitrus-dev/openapi/vitrus-dev-ingest-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Vitrus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vitrus secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Vitrus
provider_slug: vitrus-dev
scheme_count: 2
schemes:
- description: 'Server-side session, not a JWT: revoking one has to be instant, which a signed token cannot do.'
  in: cookie
  name: session
  parameter: vitrus_session
  sources:
  - openapi/vitrus-dev-openapi.json
  type: apiKey
- description: 'Workspace API key (vk_…), created under Workspace → API keys. Read-only: accepted by the read endpoints only. Header only — a key in the URL is refused. 600 requests a minute per key.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/vitrus-dev-openapi.json
  type: http
slug: vitrus-dev-authentication
source_filename: vitrus-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vitrus-dev-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: session\n  type: apiKey\n  in: cookie\n  parameter: vitrus_session\n  description: 'Server-side session, not a JWT: revoking one has to be instant, which a signed\n    token cannot do.'\n  sources:\n  - openapi/vitrus-dev-openapi.json\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Workspace API key (vk_…), created under Workspace → API keys. Read-only: accepted\n    by the read endpoints only. Header only — a key in the URL is refused. 600 requests a minute\n    per key.'\n  sources:\n  - openapi/vitrus-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vitrus-dev/authentication/vitrus-dev-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Analytics
- Open Source
- Mobile
- Web
- Artificial Intelligence
---
