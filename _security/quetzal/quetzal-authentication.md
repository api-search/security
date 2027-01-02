---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: quetzal-chat-api-openapi.yml
  format: yaml
  label: Quetzal Chat API
  slug: quetzal-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quetzal/openapi/quetzal-chat-api-openapi.yml
- filename: quetzal-translate-api-openapi.yml
  format: yaml
  label: Quetzal Translate API
  slug: quetzal-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quetzal/openapi/quetzal-translate-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Quetzal Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quetzal secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Quetzal
provider_slug: quetzal
scheme_count: 1
schemes:
- description: API key authentication. You can obtain your API key by registering on your [project dashboard](https://getquetzal.com/dashboard/settings/project/0).
  in: header
  name: APIKeyAuth
  parameter: api-key
  sources:
  - openapi/quetzal-openapi.yml
  type: apiKey
slug: quetzal-authentication
source_filename: quetzal-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/quetzal-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyAuth\n  type: apiKey\n  in: header\n  parameter: api-key\n  description: API key authentication. You can obtain your API key by registering on your [project\n    dashboard](https://getquetzal.com/dashboard/settings/project/0).\n  sources:\n  - openapi/quetzal-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/quetzal/authentication/quetzal-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Localization
- Internationalization
- Translation
- Artificial Intelligence
- Developer Tools
- GitHub
---
