---
anonymous_access: false
api_key_in: []
api_specs:
- filename: amazee-io-auth-api-openapi.yml
  format: yaml
  label: amazee.io Auth API
  slug: amazee-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-auth-api-openapi.yml
- filename: amazee-io-health-api-openapi.yml
  format: yaml
  label: amazee.io Health API
  slug: amazee-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-health-api-openapi.yml
- filename: amazee-io-public-api-openapi.yml
  format: yaml
  label: amazee.io Public API
  slug: amazee-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-public-api-openapi.yml
- filename: amazee-io-system-api-openapi.yml
  format: yaml
  label: amazee.io System API
  slug: amazee-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazee-io/openapi/amazee-io-system-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: amazee.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: amazee.io secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: amazee.io
provider_slug: amazee-io
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: 'Enter your JWT token in the format: Bearer <token>'
  name: Bearer
  scheme: bearer
  sources:
  - openapi/amazee-io-private-ai-keys-openapi.yml
  type: http
slug: amazee-io-authentication
source_filename: amazee-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/amazee-io-private-ai-keys-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: Bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Enter your JWT token in the format: Bearer <token>'\n  sources:\n  - openapi/amazee-io-private-ai-keys-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/amazee-io/authentication/amazee-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Hosting
- Kubernetes
- Drupal
- Open Source
- Platform-as-a-Service
- AI Gateway
- GraphQL
---
