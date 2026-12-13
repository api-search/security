---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: polyblog-io-articles-api-openapi.yml
  format: yaml
  label: Polyblog Articles API
  slug: polyblog-io-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyblog-io/openapi/polyblog-io-articles-api-openapi.yml
- filename: polyblog-io-blogs-api-openapi.yml
  format: yaml
  label: Polyblog Blogs API
  slug: polyblog-io-blogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyblog-io/openapi/polyblog-io-blogs-api-openapi.yml
- filename: polyblog-io-topics-api-openapi.yml
  format: yaml
  label: Polyblog Topics API
  slug: polyblog-io-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyblog-io/openapi/polyblog-io-topics-api-openapi.yml
- filename: polyblog-io-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Polyblog Webhook subscriptions API
  slug: polyblog-io-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polyblog-io/openapi/polyblog-io-webhook-subscriptions-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Polyblog Authentication
name_suffix: Authentication
oauth_flows: []
overview: Polyblog secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Polyblog
provider_slug: polyblog-io
scheme_count: 2
schemes:
- description: 'HTTP Basic auth carrying only the API key secret: Authorization: Basic base64(<key secret>).'
  name: apiKey
  scheme: basic
  sources:
  - openapi/polyblog-io-openapi.json
  type: http
- description: 'Operator session token issued by the Polyblog dashboard: Authorization: Token <access token>.'
  in: header
  name: accessToken
  parameter: Authorization
  sources:
  - openapi/polyblog-io-openapi.json
  type: apiKey
slug: polyblog-io-authentication
source_filename: polyblog-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/polyblog-io-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: basic\n  description: 'HTTP Basic auth carrying only the API key secret: Authorization: Basic base64(<key\n    secret>).'\n  sources:\n  - openapi/polyblog-io-openapi.json\n- name: accessToken\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Operator session token issued by the Polyblog dashboard: Authorization: Token\n    <access token>.'\n  sources:\n  - openapi/polyblog-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/polyblog-io/authentication/polyblog-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Multilingual
- Publishing
- Blog
- Software-as-a-Service
---
