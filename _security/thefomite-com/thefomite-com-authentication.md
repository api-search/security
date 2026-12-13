---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thefomite-com-census-api-openapi.yml
  format: yaml
  label: The Fomite Census API
  slug: thefomite-com-census-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefomite-com/openapi/thefomite-com-census-api-openapi.yml
- filename: thefomite-com-vault-api-openapi.yml
  format: yaml
  label: The Fomite Vault API
  slug: thefomite-com-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefomite-com/openapi/thefomite-com-vault-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: The Fomite Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Fomite secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: The Fomite
provider_slug: thefomite-com
scheme_count: 1
schemes:
- description: The token returned by createVault.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/thefomite-com-openapi.json
  type: http
slug: thefomite-com-authentication
source_filename: thefomite-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/thefomite-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: The token returned by createVault.\n  sources:\n  - openapi/thefomite-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/thefomite-com/authentication/thefomite-com-authentication.yml
summary_line: http · 1 scheme
tags:
- AI Agents
- Data
- OpenAPI
- Tools
- Monitoring
---
