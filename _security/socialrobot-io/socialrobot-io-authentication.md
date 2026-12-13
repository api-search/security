---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: socialrobot-io-accounts-api-openapi.yml
  format: yaml
  label: SocialRobot Accounts API
  slug: socialrobot-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-accounts-api-openapi.yml
- filename: socialrobot-io-analytics-api-openapi.yml
  format: yaml
  label: SocialRobot Analytics API
  slug: socialrobot-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-analytics-api-openapi.yml
- filename: socialrobot-io-media-api-openapi.yml
  format: yaml
  label: SocialRobot Media API
  slug: socialrobot-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-media-api-openapi.yml
- filename: socialrobot-io-pinterest-api-openapi.yml
  format: yaml
  label: SocialRobot Pinterest API
  slug: socialrobot-io-pinterest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-pinterest-api-openapi.yml
- filename: socialrobot-io-posts-api-openapi.yml
  format: yaml
  label: SocialRobot Posts API
  slug: socialrobot-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-posts-api-openapi.yml
- filename: socialrobot-io-schedulers-api-openapi.yml
  format: yaml
  label: SocialRobot Schedulers API
  slug: socialrobot-io-schedulers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-schedulers-api-openapi.yml
- filename: socialrobot-io-tiktok-api-openapi.yml
  format: yaml
  label: SocialRobot Tik Tok API
  slug: socialrobot-io-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-tiktok-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SocialRobot Authentication
name_suffix: Authentication
oauth_flows: []
overview: SocialRobot secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SocialRobot
provider_slug: socialrobot-io
scheme_count: 1
schemes:
- description: API Key authentication
  in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/socialrobot-io-openapi.json
  type: apiKey
slug: socialrobot-io-authentication
source_filename: socialrobot-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/socialrobot-io-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API Key authentication\n  sources:\n  - openapi/socialrobot-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/socialrobot-io/authentication/socialrobot-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Social Media
- Scheduling
- Artificial Intelligence
- Small Business
- Automation
---
