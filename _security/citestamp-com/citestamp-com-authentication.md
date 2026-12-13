---
anonymous_access: false
api_key_in: []
api_specs:
- filename: citestamp-com-openapi.yml
  format: yaml
  label: CiteStamp Ask API
  slug: citestamp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citestamp-com/openapi/citestamp-com-openapi.yml
- filename: citestamp-com-openapi.yml
  format: yaml
  label: CiteStamp reference-check API
  slug: citestamp-com-check
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citestamp-com/openapi/citestamp-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: CiteStamp Authentication
name_suffix: Authentication
oauth_flows: []
overview: CiteStamp secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: CiteStamp
provider_slug: citestamp-com
scheme_count: 1
schemes:
- description: 'Required on /api/v1/check: a reference-check key (cs_chk_...), issued by agreement. Pro tokens and signing keys get 403 there.'
  name: checkKey
  scheme: bearer
  sources:
  - openapi/citestamp-com-openapi.yml
  type: http
slug: citestamp-com-authentication
source_filename: citestamp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: derived\nsource: openapi/citestamp-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: checkKey\n  type: http\n  scheme: bearer\n  description: 'Required on /api/v1/check: a reference-check key (cs_chk_...), issued by agreement.\n    Pro tokens and signing keys get 403 there.'\n  sources:\n  - openapi/citestamp-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/citestamp-com/authentication/citestamp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Citation Graph
- Scholarly Metadata
- Bibliography Checking
- AI Integration
- Publishers
- Research Integrity
- DOI
- Open Data
- MCP
---
