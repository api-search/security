---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: bringnoise-com-blog-api-openapi.yml
  format: yaml
  label: Noise Blog API
  slug: bringnoise-com-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-blog-api-openapi.yml
- filename: bringnoise-com-discover-api-openapi.yml
  format: yaml
  label: Noise Discover API
  slug: bringnoise-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-discover-api-openapi.yml
- filename: bringnoise-com-episodes-api-openapi.yml
  format: yaml
  label: Noise Episodes API
  slug: bringnoise-com-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-episodes-api-openapi.yml
- filename: bringnoise-com-people-api-openapi.yml
  format: yaml
  label: Noise People API
  slug: bringnoise-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-people-api-openapi.yml
- filename: bringnoise-com-shows-api-openapi.yml
  format: yaml
  label: Noise Shows API
  slug: bringnoise-com-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-shows-api-openapi.yml
- filename: bringnoise-com-topics-api-openapi.yml
  format: yaml
  label: Noise Topics API
  slug: bringnoise-com-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-topics-api-openapi.yml
- filename: bringnoise-com-transcripts-api-openapi.yml
  format: yaml
  label: Noise Transcripts API
  slug: bringnoise-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-transcripts-api-openapi.yml
- filename: bringnoise-com-votes-api-openapi.yml
  format: yaml
  label: Noise Votes API
  slug: bringnoise-com-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bringnoise-com/openapi/bringnoise-com-votes-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Noise Authentication
name_suffix: Authentication
oauth_flows: []
overview: Noise secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Noise
provider_slug: bringnoise-com
scheme_count: 2
schemes:
- description: A signed-in Noise session (email code sign-in in the app). Not needed for any public read.
  in: cookie
  name: session
  parameter: noise_s
  sources:
  - openapi/bringnoise-com-openapi.json
  type: apiKey
- description: Any value. Required on every write, so a plain HTML form on another site can't make one.
  in: header
  name: client
  parameter: X-Noise-Client
  sources:
  - openapi/bringnoise-com-openapi.json
  type: apiKey
slug: bringnoise-com-authentication
source_filename: bringnoise-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/bringnoise-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: session\n  type: apiKey\n  in: cookie\n  parameter: noise_s\n  description: A signed-in Noise session (email code sign-in in the app). Not needed for any\n    public read.\n  sources:\n  - openapi/bringnoise-com-openapi.json\n- name: client\n  type: apiKey\n  in: header\n  parameter: X-Noise-Client\n  description: Any value. Required on every write, so a plain HTML form on another site can't\n    make one.\n  sources:\n  - openapi/bringnoise-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/bringnoise-com/authentication/bringnoise-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Podcasts
- Audience Engagement
- Community
- Free Platform
---
