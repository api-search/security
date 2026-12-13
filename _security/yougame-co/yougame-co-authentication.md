---
anonymous_access: false
api_key_in: []
api_specs:
- filename: yougame-co-agent-api-openapi.yml
  format: yaml
  label: YouGame Agent API
  slug: yougame-co-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-agent-api-openapi.yml
- filename: yougame-co-check-build-api-openapi.yml
  format: yaml
  label: YouGame Check Build API
  slug: yougame-co-check-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-check-build-api-openapi.yml
- filename: yougame-co-publish-md-api-openapi.yml
  format: yaml
  label: YouGame Publish.md API
  slug: yougame-co-publish-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-publish-md-api-openapi.yml
- filename: yougame-co-sdk-md-api-openapi.yml
  format: yaml
  label: YouGame Sdk.md API
  slug: yougame-co-sdk-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-sdk-md-api-openapi.yml
- filename: yougame-co-upload-api-openapi.yml
  format: yaml
  label: YouGame Upload API
  slug: yougame-co-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-upload-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: YouGame Authentication
name_suffix: Authentication
oauth_flows: []
overview: YouGame secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: YouGame
provider_slug: yougame-co
scheme_count: 1
schemes:
- description: The creator's API key (yg_…), made at /account under Coding agents.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/yougame-co-openapi.json
  type: http
slug: yougame-co-authentication
source_filename: yougame-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/yougame-co-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: The creator's API key (yg_…), made at /account under Coding agents.\n  sources:\n  - openapi/yougame-co-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/yougame-co/authentication/yougame-co-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Gaming
- Browser Games
- Community
- User Generated Content
---
