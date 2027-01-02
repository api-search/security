---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sheevook-com-account-api-openapi.yml
  format: yaml
  label: Sheevook Account API
  slug: sheevook-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-account-api-openapi.yml
- filename: sheevook-com-analytics-api-openapi.yml
  format: yaml
  label: Sheevook Analytics API
  slug: sheevook-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-analytics-api-openapi.yml
- filename: sheevook-com-content-api-openapi.yml
  format: yaml
  label: Sheevook Content API
  slug: sheevook-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-content-api-openapi.yml
- filename: sheevook-com-inbox-api-openapi.yml
  format: yaml
  label: Sheevook Inbox API
  slug: sheevook-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-inbox-api-openapi.yml
- filename: sheevook-com-media-api-openapi.yml
  format: yaml
  label: Sheevook Media API
  slug: sheevook-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-media-api-openapi.yml
- filename: sheevook-com-posts-api-openapi.yml
  format: yaml
  label: Sheevook Posts API
  slug: sheevook-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-posts-api-openapi.yml
- filename: sheevook-com-webhooks-api-openapi.yml
  format: yaml
  label: Sheevook Webhooks API
  slug: sheevook-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Sheevook Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sheevook secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sheevook
provider_slug: sheevook-com
scheme_count: 1
schemes:
- description: 'A key made on the Integrations screen. Scopes: `content:read` (read content), `content:write` (create drafts), `posts:read` (read posts), `analytics:read` (read analytics), `inbox:read` (read the inbox), `webhooks:write` (manage webhooks), `media:write` (add images and video).'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/sheevook-com-openapi.json
  type: http
slug: sheevook-com-authentication
source_filename: sheevook-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: derived\nsource: openapi/sheevook-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'A key made on the Integrations screen. Scopes: `content:read` (read content),\n    `content:write` (create drafts), `posts:read` (read posts), `analytics:read` (read analytics),\n    `inbox:read` (read the inbox), `webhooks:write` (manage webhooks), `media:write` (add images\n    and video).'\n  sources:\n  - openapi/sheevook-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sheevook-com/authentication/sheevook-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Social Media
- Marketing
- Software-as-a-Service
- Publishing
- Automation
---
