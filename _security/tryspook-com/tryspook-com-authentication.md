---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tryspook-com-agent-api-openapi.yml
  format: yaml
  label: Spook Agent API
  slug: tryspook-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryspook-com/openapi/tryspook-com-agent-api-openapi.yml
- filename: tryspook-com-agent-public-api-openapi.yml
  format: yaml
  label: Spook Agent Public API
  slug: tryspook-com-agent-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryspook-com/openapi/tryspook-com-agent-public-api-openapi.yml
- filename: tryspook-com-free-tools-api-openapi.yml
  format: yaml
  label: Spook Free Tools API
  slug: tryspook-com-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryspook-com/openapi/tryspook-com-free-tools-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Spook Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spook secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Spook
provider_slug: tryspook-com
scheme_count: 1
schemes:
- description: 'An account API key: spook_agent_...'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/tryspook-com-openapi.yml
  type: http
slug: tryspook-com-authentication
source_filename: tryspook-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tryspook-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'An account API key: spook_agent_...'\n  sources:\n  - openapi/tryspook-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/tryspook-com/authentication/tryspook-com-authentication.yml
summary_line: http · 1 scheme
tags:
- SEO
- Automation
- Content
- Artificial Intelligence
- Marketing
- Small Business
---
