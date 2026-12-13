---
anonymous_access: false
api_key_in: []
api_specs:
- filename: send0-dev-api-keys-api-openapi.yml
  format: yaml
  label: send0 API keys API
  slug: send0-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-api-keys-api-openapi.yml
- filename: send0-dev-drafts-api-openapi.yml
  format: yaml
  label: send0 Drafts API
  slug: send0-dev-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-drafts-api-openapi.yml
- filename: send0-dev-events-api-openapi.yml
  format: yaml
  label: send0 Events API
  slug: send0-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-events-api-openapi.yml
- filename: send0-dev-inboxes-api-openapi.yml
  format: yaml
  label: send0 Inboxes API
  slug: send0-dev-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-inboxes-api-openapi.yml
- filename: send0-dev-messages-api-openapi.yml
  format: yaml
  label: send0 Messages API
  slug: send0-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-messages-api-openapi.yml
- filename: send0-dev-threads-api-openapi.yml
  format: yaml
  label: send0 Threads API
  slug: send0-dev-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-threads-api-openapi.yml
- filename: send0-dev-usage-api-openapi.yml
  format: yaml
  label: send0 Usage API
  slug: send0-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-usage-api-openapi.yml
- filename: send0-dev-webhooks-api-openapi.yml
  format: yaml
  label: send0 Webhooks API
  slug: send0-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/send0-dev/openapi/send0-dev-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: send0 Authentication
name_suffix: Authentication
oauth_flows: []
overview: send0 secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: send0
provider_slug: send0-dev
scheme_count: 1
schemes:
- description: 'API key: s0_live_… or s0_test_…'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/send0-dev-openapi.json
  type: http
slug: send0-dev-authentication
source_filename: send0-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/send0-dev-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key: s0_live_… or s0_test_…'\n  sources:\n  - openapi/send0-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/send0-dev/authentication/send0-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Email
- Artificial Intelligence
- Open Source
- Communications
---
