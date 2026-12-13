---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vigilnotary-com-agent-api-openapi.yml
  format: yaml
  label: Vigil Agent API
  slug: vigilnotary-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vigilnotary-com/openapi/vigilnotary-com-agent-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Vigil Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vigil secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vigil
provider_slug: vigilnotary-com
scheme_count: 1
schemes:
- description: Opaque token returned in X-Vigil-Recovery-Token after authorization; not a wallet private key.
  name: recoveryToken
  scheme: bearer
  sources:
  - openapi/vigilnotary-com-openapi.json
  type: http
slug: vigilnotary-com-authentication
source_filename: vigilnotary-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vigilnotary-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: recoveryToken\n  type: http\n  scheme: bearer\n  description: Opaque token returned in X-Vigil-Recovery-Token after authorization; not a wallet\n    private key.\n  sources:\n  - openapi/vigilnotary-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vigilnotary-com/authentication/vigilnotary-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Trust
- Security
- Agents
- Infrastructure
---
