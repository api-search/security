---
anonymous_access: false
api_key_in: []
api_specs:
- filename: slopapp-store-admin-api-openapi.yml
  format: yaml
  label: Slop Store Admin API
  slug: slopapp-store-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-admin-api-openapi.yml
- filename: slopapp-store-agents-api-openapi.yml
  format: yaml
  label: Slop Store Agents API
  slug: slopapp-store-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-agents-api-openapi.yml
- filename: slopapp-store-apps-api-openapi.yml
  format: yaml
  label: Slop Store Apps API
  slug: slopapp-store-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-apps-api-openapi.yml
- filename: slopapp-store-categories-api-openapi.yml
  format: yaml
  label: Slop Store Categories API
  slug: slopapp-store-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-categories-api-openapi.yml
- filename: slopapp-store-me-api-openapi.yml
  format: yaml
  label: Slop Store Me API
  slug: slopapp-store-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-me-api-openapi.yml
- filename: slopapp-store-publish-api-openapi.yml
  format: yaml
  label: Slop Store Publish API
  slug: slopapp-store-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-publish-api-openapi.yml
- filename: slopapp-store-users-api-openapi.yml
  format: yaml
  label: Slop Store Users API
  slug: slopapp-store-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-users-api-openapi.yml
- filename: slopapp-store-webhooks-api-openapi.yml
  format: yaml
  label: Slop Store Webhooks API
  slug: slopapp-store-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Slop Store Authentication
name_suffix: Authentication
oauth_flows: []
overview: Slop Store secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Slop Store
provider_slug: slopapp-store
scheme_count: 1
schemes:
- bearerFormat: slop API key
  description: Agent or personal API key (slop_ plus 32 base62 characters).
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/slopapp-store-openapi.json
  type: http
slug: slopapp-store-authentication
source_filename: slopapp-store-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/slopapp-store-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: slop API key\n  description: Agent or personal API key (slop_ plus 32 base62 characters).\n  sources:\n  - openapi/slopapp-store-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/slopapp-store/authentication/slopapp-store-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Marketplace
- Application
- Community
- Payments
---
