---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: tutorializer-com-projects-api-openapi.yml
  format: yaml
  label: Tutorializer Projects API
  slug: tutorializer-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorializer-com/openapi/tutorializer-com-projects-api-openapi.yml
- filename: tutorializer-com-speeches-api-openapi.yml
  format: yaml
  label: Tutorializer Speeches API
  slug: tutorializer-com-speeches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorializer-com/openapi/tutorializer-com-speeches-api-openapi.yml
- filename: tutorializer-com-tutorials-api-openapi.yml
  format: yaml
  label: Tutorializer Tutorials API
  slug: tutorializer-com-tutorials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorializer-com/openapi/tutorializer-com-tutorials-api-openapi.yml
- filename: tutorializer-com-videos-api-openapi.yml
  format: yaml
  label: Tutorializer Videos API
  slug: tutorializer-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorializer-com/openapi/tutorializer-com-videos-api-openapi.yml
- filename: tutorializer-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Tutorializer Webhook subscriptions API
  slug: tutorializer-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tutorializer-com/openapi/tutorializer-com-webhook-subscriptions-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Tutorializer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tutorializer secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Tutorializer
provider_slug: tutorializer-com
scheme_count: 2
schemes:
- description: 'HTTP Basic auth carrying only the API key secret: `Authorization: Basic base64(<key secret>)`.'
  name: apiKey
  scheme: basic
  sources:
  - openapi/tutorializer-com-openapi.json
  type: http
- description: 'Operator session token issued by the Tutorializer dashboard: `Authorization: Token <access token>`.'
  in: header
  name: accessToken
  parameter: Authorization
  sources:
  - openapi/tutorializer-com-openapi.json
  type: apiKey
slug: tutorializer-com-authentication
source_filename: tutorializer-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tutorializer-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: basic\n  description: 'HTTP Basic auth carrying only the API key secret: `Authorization: Basic base64(<key\n    secret>)`.'\n  sources:\n  - openapi/tutorializer-com-openapi.json\n- name: accessToken\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Operator session token issued by the Tutorializer dashboard: `Authorization:\n    Token <access token>`.'\n  sources:\n  - openapi/tutorializer-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tutorializer-com/authentication/tutorializer-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Video
- Multilingual
- Developer Portal
---
