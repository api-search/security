---
anonymous_access: false
api_key_in: []
api_specs:
- filename: signathing-com-account-api-openapi.yml
  format: yaml
  label: Signathing Account API
  slug: signathing-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signathing-com/openapi/signathing-com-account-api-openapi.yml
- filename: signathing-com-documents-api-openapi.yml
  format: yaml
  label: Signathing Documents API
  slug: signathing-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signathing-com/openapi/signathing-com-documents-api-openapi.yml
- filename: signathing-com-templates-api-openapi.yml
  format: yaml
  label: Signathing Templates API
  slug: signathing-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signathing-com/openapi/signathing-com-templates-api-openapi.yml
- filename: signathing-com-usage-api-openapi.yml
  format: yaml
  label: Signathing Usage API
  slug: signathing-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signathing-com/openapi/signathing-com-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Signathing Authentication
name_suffix: Authentication
oauth_flows: []
overview: Signathing secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Signathing
provider_slug: signathing-com
scheme_count: 1
schemes:
- description: An API key from signathing.com/dashboard/api, e.g. sk_live_...
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/signathing-com-openapi.yml
  type: http
slug: signathing-com-authentication
source_filename: signathing-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: derived\nsource: openapi/signathing-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An API key from signathing.com/dashboard/api, e.g. sk_live_...\n  sources:\n  - openapi/signathing-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/signathing-com/authentication/signathing-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- E-Signature
- Free
- Document Management
- Webhook
- MCP
---
