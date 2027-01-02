---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pinin-ai-account-api-openapi.yml
  format: yaml
  label: Pinin Account API
  slug: pinin-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-account-api-openapi.yml
- filename: pinin-ai-health-api-openapi.yml
  format: yaml
  label: Pinin Health API
  slug: pinin-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-health-api-openapi.yml
- filename: pinin-ai-keys-api-openapi.yml
  format: yaml
  label: Pinin Keys API
  slug: pinin-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-keys-api-openapi.yml
- filename: pinin-ai-modes-api-openapi.yml
  format: yaml
  label: Pinin Modes API
  slug: pinin-ai-modes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-modes-api-openapi.yml
- filename: pinin-ai-restorations-api-openapi.yml
  format: yaml
  label: Pinin Restorations API
  slug: pinin-ai-restorations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-restorations-api-openapi.yml
- filename: pinin-ai-usage-api-openapi.yml
  format: yaml
  label: Pinin Usage API
  slug: pinin-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-usage-api-openapi.yml
- filename: pinin-ai-webhooks-api-openapi.yml
  format: yaml
  label: Pinin Webhooks API
  slug: pinin-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinin-ai/openapi/pinin-ai-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pinin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pinin secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pinin
provider_slug: pinin-ai
scheme_count: 1
schemes:
- description: 'An API key: `Authorization: Bearer pnn_live_…`.'
  key_prefixes:
    live: pnn_live_
    test: pnn_test_
  name: bearerAuth
  per_key_controls:
  - requests-per-minute limit (1-300)
  - optional monthly credit cap (1-100000)
  - expiry (expires_in_days)
  - rotation (POST /keys/{id}/rotate)
  scheme: bearer
  scopes:
  - description: Fetch jobs, statuses and download links.
    name: restorations:read
  - description: Submit images and spend credits.
    name: restorations:write
  - description: Account details, limits and usage analytics.
    name: usage:read
  - description: Create, edit, test and inspect endpoints.
    name: webhooks:manage
  - description: Create, rotate, edit and revoke API keys.
    name: keys:manage
  sources:
  - openapi/pinin-ai-openapi.yml
  storage: Keys are hashed at rest, so a lost key is rotated, never recovered.
  type: http
slug: pinin-ai-authentication
source_filename: pinin-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://pinin.ai/developers/docs/#authentication\n- openapi/pinin-ai-openapi.yml\nsummary:\n  types:\n  - http\n  two_factor: Optional account 2FA for the web console (changelog 2026-12-08); not an API auth scheme.\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'An API key: `Authorization: Bearer pnn_live_…`.'\n  sources:\n  - openapi/pinin-ai-openapi.yml\n  key_prefixes:\n    live: pnn_live_\n    test: pnn_test_\n  storage: Keys are hashed at rest, so a lost key is rotated, never recovered.\n  scopes:\n  - name: restorations:read\n    description: Fetch jobs, statuses and download links.\n  - name: restorations:write\n    description: Submit images and spend credits.\n  - name: usage:read\n    description: Account details, limits and usage analytics.\n  - name: webhooks:manage\n    description: Create, edit, test and inspect endpoints.\n  - name: keys:manage\n    description: Create, rotate,\
  \ edit and revoke API keys.\n  per_key_controls:\n  - requests-per-minute limit (1-300)\n  - optional monthly credit cap (1-100000)\n  - expiry (expires_in_days)\n  - rotation (POST /keys/{id}/rotate)\ndocs: https://pinin.ai/developers/docs/#authentication\n"
source_yaml_url: https://artifacts.apis.io/pinin-ai/authentication/pinin-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Photo Restoration
- Artificial Intelligence
- Image Processing
- Colorization
- Upscaling
- MCP
- Webhook
---
