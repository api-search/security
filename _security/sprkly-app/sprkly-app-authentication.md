---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sprkly-app-connections-api-openapi.yml
  format: yaml
  label: Sprkly Connections API
  slug: sprkly-app-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprkly-app/openapi/sprkly-app-connections-api-openapi.yml
- filename: sprkly-app-health-api-openapi.yml
  format: yaml
  label: Sprkly Health API
  slug: sprkly-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprkly-app/openapi/sprkly-app-health-api-openapi.yml
- filename: sprkly-app-me-api-openapi.yml
  format: yaml
  label: Sprkly Me API
  slug: sprkly-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprkly-app/openapi/sprkly-app-me-api-openapi.yml
- filename: sprkly-app-media-api-openapi.yml
  format: yaml
  label: Sprkly Media API
  slug: sprkly-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprkly-app/openapi/sprkly-app-media-api-openapi.yml
- filename: sprkly-app-posts-api-openapi.yml
  format: yaml
  label: Sprkly Posts API
  slug: sprkly-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprkly-app/openapi/sprkly-app-posts-api-openapi.yml
- filename: sprkly-app-publish-api-openapi.yml
  format: yaml
  label: Sprkly Publish API
  slug: sprkly-app-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprkly-app/openapi/sprkly-app-publish-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Sprkly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sprkly secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sprkly
provider_slug: sprkly-app
scheme_count: 1
schemes:
- description: 'sprkly API key created in Settings, sent as `Authorization: Bearer <key>`. Scopes: post:write, post:read, media:write, account:read, automation:read, automation:write. inbox:read and inbox:write are for the MCP inbox tools and are only on keys made with inbox access ticked.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/sprkly-app-openapi.yml
  type: http
slug: sprkly-app-authentication
source_filename: sprkly-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/sprkly-app-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'sprkly API key created in Settings, sent as `Authorization: Bearer <key>`. Scopes:\n    post:write, post:read, media:write, account:read, automation:read, automation:write. inbox:read\n    and inbox:write are for the MCP inbox tools and are only on keys made with inbox access\n    ticked.'\n  sources:\n  - openapi/sprkly-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/sprkly-app/authentication/sprkly-app-authentication.yml
summary_line: http · 1 scheme
tags:
- Social Media
- Automation
- Artificial Intelligence
- Marketing
- Software-as-a-Service
---
