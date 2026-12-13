---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ispbills-openapi.yml
  format: yaml
  label: ISPbills Public API
  slug: ispbills-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ispbills/openapi/ispbills-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ISPbills Authentication
name_suffix: Authentication
oauth_flows: []
overview: ISPbills secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ISPbills
provider_slug: ispbills
scheme_count: 1
schemes:
- bearerFormat: API token
  description: Opaque 64-character Bearer token returned by POST /auth/token in exchange for an owner-provisioned client_id and client_secret (JSON body). Each exchange generates a new token. POST /auth/revoke clears the stored token; client records are cached for up to 300 seconds, so revocation is not instantaneous.
  name: bearerAuth
  revoke_endpoint: https://app.ispbills.com/api/v2/auth/revoke
  scheme: bearer
  sources:
  - openapi/ispbills-openapi.yml
  - https://ispbills.com/api-guide.md
  token_endpoint: https://app.ispbills.com/api/v2/auth/token
  type: http
slug: ispbills-authentication
source_filename: ispbills-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: searched\nsource: https://ispbills.com/api-guide.md\ndocs: https://ispbills.com/api-guide.md\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API token\n  description: Opaque 64-character Bearer token returned by POST /auth/token in exchange for an owner-provisioned client_id and client_secret\n    (JSON body). Each exchange generates a new token. POST /auth/revoke clears the stored token; client records are cached for up to 300 seconds,\n    so revocation is not instantaneous.\n  token_endpoint: https://app.ispbills.com/api/v2/auth/token\n  revoke_endpoint: https://app.ispbills.com/api/v2/auth/revoke\n  sources:\n  - openapi/ispbills-openapi.yml\n  - https://ispbills.com/api-guide.md\nonboarding: An ISP account owner provisions an API client in API Management (https://ispbills.com/docs/en/api_management/); there is no anonymous\n  client registration.\nnote: 'Custom client-credential\
  \ exchange, explicitly not a general OAuth authorization-code, delegated-identity or dynamic-registration service.\n  The MCP server at https://app.ispbills.com/mcp requires no authentication (server card authentication.required: false).'\n"
source_yaml_url: https://artifacts.apis.io/ispbills/authentication/ispbills-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- ISP
- Billing
- RADIUS
- Network Operations
- Mikro Tik
- FTTH
- MCP
---
