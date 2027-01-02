---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: blotato-accounts-api-openapi.yml
  format: yaml
  label: Blotato Accounts API
  slug: blotato-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-accounts-api-openapi.yml
- filename: blotato-analytics-api-openapi.yml
  format: yaml
  label: Blotato Analytics API
  slug: blotato-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-analytics-api-openapi.yml
- filename: blotato-automations-api-openapi.yml
  format: yaml
  label: Blotato Automations API
  slug: blotato-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-automations-api-openapi.yml
- filename: blotato-billing-api-openapi.yml
  format: yaml
  label: Blotato Billing API
  slug: blotato-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-billing-api-openapi.yml
- filename: blotato-comments-api-openapi.yml
  format: yaml
  label: Blotato Comments API
  slug: blotato-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-comments-api-openapi.yml
- filename: blotato-messaging-api-openapi.yml
  format: yaml
  label: Blotato Messaging API
  slug: blotato-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-messaging-api-openapi.yml
- filename: blotato-publishing-api-openapi.yml
  format: yaml
  label: Blotato Publishing API
  slug: blotato-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-publishing-api-openapi.yml
- filename: blotato-video-api-openapi.yml
  format: yaml
  label: Blotato Video API
  slug: blotato-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-video-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Blotato Authentication
name_suffix: Authentication
oauth_flows: []
overview: Blotato secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Blotato
provider_slug: blotato
scheme_count: 1
schemes:
- in: header
  name: apiKey
  parameter: blotato-api-key
  sources:
  - openapi/blotato-accounts-api-openapi.yml
  - openapi/blotato-analytics-api-openapi.yml
  - openapi/blotato-automations-api-openapi.yml
  - openapi/blotato-billing-api-openapi.yml
  - openapi/blotato-comments-api-openapi.yml
  - openapi/blotato-messaging-api-openapi.yml
  - openapi/blotato-publishing-api-openapi.yml
  - openapi/blotato-video-api-openapi.yml
  type: apiKey
slug: blotato-authentication
source_filename: blotato-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://help.blotato.com/api-and-mcp-concepts/authentication.md\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: blotato-api-key\n  sources:\n  - openapi/blotato-accounts-api-openapi.yml\n  - openapi/blotato-analytics-api-openapi.yml\n  - openapi/blotato-automations-api-openapi.yml\n  - openapi/blotato-billing-api-openapi.yml\n  - openapi/blotato-comments-api-openapi.yml\n  - openapi/blotato-messaging-api-openapi.yml\n  - openapi/blotato-publishing-api-openapi.yml\n  - openapi/blotato-video-api-openapi.yml\ndocs: https://help.blotato.com/api-and-mcp-concepts/authentication.md\nnotes: Keys are generated at Settings > API and need a paid plan. The MCP server also accepts OAuth and the same\n  key as a Bearer token.\n"
source_yaml_url: https://artifacts.apis.io/blotato/authentication/blotato-authentication.yml
summary_line: apiKey · header apiKey · 1 scheme
tags:
- Social Media
- Publishing
- AI Content
- Automation
- Content Creation
---
