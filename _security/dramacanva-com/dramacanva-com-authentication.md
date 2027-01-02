---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dramacanva-com-openapi.yml
  format: yaml
  label: DramaCanvas REST API
  slug: dramacanvas-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dramacanva-com/openapi/dramacanva-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: DramaCanvas Authentication
name_suffix: Authentication
oauth_flows: []
overview: DramaCanvas secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: DramaCanvas
provider_slug: dramacanva-com
scheme_count: 1
schemes:
- bearerFormat: DramaCanvas Access key
  name: accessKey
  scheme: bearer
  sources:
  - openapi/dramacanva-com-openapi.yml
  type: http
slug: dramacanva-com-authentication
source_filename: dramacanva-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/dramacanva-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: accessKey\n  type: http\n  scheme: bearer\n  bearerFormat: DramaCanvas Access key\n  sources:\n  - openapi/dramacanva-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/dramacanva-com/authentication/dramacanva-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- AI Video Generation
- Filmmaking
- Generative AI
- MCP
- Storyboards
- Creative Tools
---
