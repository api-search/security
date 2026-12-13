---
anonymous_access: false
api_key_in: []
api_specs:
- filename: relux-works-inquiries-api-openapi.yml
  format: yaml
  label: Relux Works Inquiries API
  slug: relux-works-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relux-works/openapi/relux-works-inquiries-api-openapi.yml
- filename: relux-works-services-api-openapi.yml
  format: yaml
  label: Relux Works Services API
  slug: relux-works-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relux-works/openapi/relux-works-services-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Relux Works Authentication
name_suffix: Authentication
oauth_flows: []
overview: Relux Works secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Relux Works
provider_slug: relux-works
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: 'Optional. Obtain via client_credentials: POST /oauth/register (open registration), then POST /oauth/token. Authenticated clients get higher rate limits. Discovery: /.well-known/oauth-authorization-server'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/relux-works-openapi.json
  type: http
slug: relux-works-authentication
source_filename: relux-works-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/relux-works-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Optional. Obtain via client_credentials: POST /oauth/register (open registration),\n    then POST /oauth/token. Authenticated clients get higher rate limits. Discovery: /.well-known/oauth-authorization-server'\n  sources:\n  - openapi/relux-works-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/relux-works/authentication/relux-works-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- MVP
- Software Development
- Vibe-Code Rescue
- Backend Services
---
