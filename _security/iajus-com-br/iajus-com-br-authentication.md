---
anonymous_access: false
api_key_in: []
api_specs:
- filename: iajus-com-br-decision-api-openapi.yml
  format: yaml
  label: IAJUS Direito Brasileiro Decision API
  slug: iajus-com-br-decision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iajus-com-br/openapi/iajus-com-br-decision-api-openapi.yml
- filename: iajus-com-br-legislacao-api-openapi.yml
  format: yaml
  label: IAJUS Direito Brasileiro Legislacao API
  slug: iajus-com-br-legislacao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iajus-com-br/openapi/iajus-com-br-legislacao-api-openapi.yml
- filename: iajus-com-br-search-api-openapi.yml
  format: yaml
  label: IAJUS Direito Brasileiro Search API
  slug: iajus-com-br-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iajus-com-br/openapi/iajus-com-br-search-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: IAJUS Direito Brasileiro Authentication
name_suffix: Authentication
oauth_flows: []
overview: IAJUS Direito Brasileiro secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: IAJUS Direito Brasileiro
provider_slug: iajus-com-br
scheme_count: 1
schemes:
- description: Chave corporativa `ik_live_…`.
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/iajus-com-br-openapi.json
  type: http
slug: iajus-com-br-authentication
source_filename: iajus-com-br-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: derived\nsource: openapi/iajus-com-br-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  description: Chave corporativa `ik_live_…`.\n  sources:\n  - openapi/iajus-com-br-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/iajus-com-br/authentication/iajus-com-br-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- LegalTech
- AI
- Brazil
- Law
---
