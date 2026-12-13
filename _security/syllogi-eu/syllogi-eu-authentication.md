---
anonymous_access: false
api_key_in: []
api_specs:
- filename: syllogi-eu-ai-api-openapi.yml
  format: yaml
  label: Syllogi AI API
  slug: syllogi-eu-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syllogi-eu/openapi/syllogi-eu-ai-api-openapi.yml
- filename: syllogi-eu-alerts-api-openapi.yml
  format: yaml
  label: Syllogi Alerts API
  slug: syllogi-eu-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syllogi-eu/openapi/syllogi-eu-alerts-api-openapi.yml
- filename: syllogi-eu-documents-api-openapi.yml
  format: yaml
  label: Syllogi Documents API
  slug: syllogi-eu-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syllogi-eu/openapi/syllogi-eu-documents-api-openapi.yml
- filename: syllogi-eu-search-api-openapi.yml
  format: yaml
  label: Syllogi Search API
  slug: syllogi-eu-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syllogi-eu/openapi/syllogi-eu-search-api-openapi.yml
- filename: syllogi-eu-webhooks-api-openapi.yml
  format: yaml
  label: Syllogi Webhooks API
  slug: syllogi-eu-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syllogi-eu/openapi/syllogi-eu-webhooks-api-openapi.yml
- filename: syllogi-eu-easa-api-openapi.yml
  format: yaml
  label: Syllogi EASA API
  slug: syllogi-eu-easa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/syllogi-eu/openapi/syllogi-eu-easa-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Syllogi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Syllogi secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Syllogi
provider_slug: syllogi-eu
scheme_count: 1
schemes:
- bearerFormat: opaque API token (syl_live_...)
  description: 'API token of an organisation (prefix syl_live_), sent as Authorization: Bearer <token>. Tokens are created by an organisation admin in the web app, can expire and carry scopes:

    - read (default): documents, search, AI endpoints, and the GET routes of alerts and webhooks

    - read:documents: the document endpoints only

    - feed:read: the Atom/RSS feed /api/v1/feed/regulatory-changes

    - alerts:write: creat'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/syllogi-eu-openapi.json
  type: http
slug: syllogi-eu-authentication
source_filename: syllogi-eu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/syllogi-eu-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: opaque API token (syl_live_...)\n  description: |-\n    API token of an organisation (prefix syl_live_), sent as Authorization: Bearer <token>. Tokens are created by an organisation admin in the web app, can expire and carry scopes:\n    - read (default): documents, search, AI endpoints, and the GET routes of alerts and webhooks\n    - read:documents: the document endpoints only\n    - feed:read: the Atom/RSS feed /api/v1/feed/regulatory-changes\n    - alerts:write: creat\n  sources:\n  - openapi/syllogi-eu-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/syllogi-eu/authentication/syllogi-eu-authentication.yml
summary_line: http · 1 scheme
tags:
- EU Law
- Legislation
- Search
- Webhook
- Company
- Legal Information
- Regulatory Change
- Aviation
- MCP
---
