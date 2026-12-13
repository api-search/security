---
anonymous_access: false
api_key_in: []
api_specs:
- filename: playablegift-com-agent-api-openapi.yml
  format: yaml
  label: Playable Gift Agent API
  slug: playablegift-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playablegift-com/openapi/playablegift-com-agent-api-openapi.yml
- filename: playablegift-com-make-api-openapi.yml
  format: yaml
  label: Playable Gift Make API
  slug: playablegift-com-make-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playablegift-com/openapi/playablegift-com-make-api-openapi.yml
- filename: playablegift-com-preview-api-openapi.yml
  format: yaml
  label: Playable Gift Preview API
  slug: playablegift-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playablegift-com/openapi/playablegift-com-preview-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Playable Gift Authentication
name_suffix: Authentication
oauth_flows: []
overview: Playable Gift secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Playable Gift
provider_slug: playablegift-com
scheme_count: 1
schemes:
- description: Private 64-character management token returned only when creating a draft. Keep it out of public content.
  name: managementToken
  scheme: bearer
  sources:
  - openapi/playablegift-com-openapi.json
  type: http
slug: playablegift-com-authentication
source_filename: playablegift-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/playablegift-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: managementToken\n  type: http\n  scheme: bearer\n  description: Private 64-character management token returned only when creating a draft. Keep\n    it out of public content.\n  sources:\n  - openapi/playablegift-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/playablegift-com/authentication/playablegift-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Gaming
- Artificial Intelligence
- Personalization
- Web
---
