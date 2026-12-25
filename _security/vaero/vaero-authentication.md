---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vaero-files-api-openapi.yml
  format: yaml
  label: Vaero Files API
  slug: vaero-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaero/openapi/vaero-files-api-openapi.yml
- filename: vaero-fine-tuning-api-openapi.yml
  format: yaml
  label: Vaero Fine Tuning API
  slug: vaero-fine-tuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaero/openapi/vaero-fine-tuning-api-openapi.yml
- filename: vaero-styling-api-openapi.yml
  format: yaml
  label: Vaero Styling API
  slug: vaero-styling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaero/openapi/vaero-styling-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vaero Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vaero secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vaero
provider_slug: vaero
scheme_count: 1
schemes:
- description: API keys are associated with a project in your organization. Include the API key in the header of your request.
  format: 'Authorization: Bearer YOUR_ACCESS_TOKEN'
  header: Authorization
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/vaero-openapi.yml
  - https://docs.vaero.co/quickstart
  type: http
slug: vaero-authentication
source_filename: vaero-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.vaero.co/quickstart\ndocs: https://docs.vaero.co/quickstart\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_ACCESS_TOKEN'\n  description: API keys are associated with a project in your organization. Include the API key in the header of your request.\n  sources:\n  - openapi/vaero-openapi.yml\n  - https://docs.vaero.co/quickstart\nnote: The docs do not describe where keys are issued, key prefixes, test vs live keys, rotation, or OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/vaero/authentication/vaero-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Content Marketing
- Generative AI
- Brand Voice
- Writing
- Y Combinator
---
