---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vultax-com-iq-api-openapi.yml
  format: yaml
  label: Vultax Research Iq API
  slug: vultax-com-iq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vultax-com/openapi/vultax-com-iq-api-openapi.yml
- filename: vultax-com-metadata-api-openapi.yml
  format: yaml
  label: Vultax Research Metadata API
  slug: vultax-com-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vultax-com/openapi/vultax-com-metadata-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Vultax Research Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vultax Research secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vultax Research
provider_slug: vultax-com
scheme_count: 1
schemes:
- name: BearerAuth
  scheme: bearer
  sources:
  - openapi/vultax-com-openapi.yml
  type: http
slug: vultax-com-authentication
source_filename: vultax-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vultax-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/vultax-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/vultax-com/authentication/vultax-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Prediction Markets
- Crypto Research
- Regulatory Intelligence
- Market Analytics
- Data Archive
- Research Tools
---
