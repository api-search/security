---
anonymous_access: false
api_key_in: []
api_specs:
- filename: modash-io-ai-search-api-openapi.yml
  format: yaml
  label: Modash AI Search API
  slug: modash-io-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-ai-search-api-openapi.yml
- filename: modash-io-collaborations-api-openapi.yml
  format: yaml
  label: Modash Collaborations API
  slug: modash-io-collaborations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-collaborations-api-openapi.yml
- filename: modash-io-email-search-api-openapi.yml
  format: yaml
  label: Modash Email Search API
  slug: modash-io-email-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-email-search-api-openapi.yml
- filename: modash-io-instagram-api-openapi.yml
  format: yaml
  label: Modash Instagram API
  slug: modash-io-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-instagram-api-openapi.yml
- filename: modash-io-instagram-raw-data-api-openapi.yml
  format: yaml
  label: Modash Instagram Raw Data API
  slug: modash-io-instagram-raw-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-instagram-raw-data-api-openapi.yml
- filename: modash-io-system-api-openapi.yml
  format: yaml
  label: Modash System API
  slug: modash-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-system-api-openapi.yml
- filename: modash-io-tiktok-api-openapi.yml
  format: yaml
  label: Modash Tik Tok API
  slug: modash-io-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-tiktok-api-openapi.yml
- filename: modash-io-tiktok-raw-data-api-openapi.yml
  format: yaml
  label: Modash TikTok Raw Data API
  slug: modash-io-tiktok-raw-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-tiktok-raw-data-api-openapi.yml
- filename: modash-io-user-account-api-openapi.yml
  format: yaml
  label: Modash User Account API
  slug: modash-io-user-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-user-account-api-openapi.yml
- filename: modash-io-youtube-api-openapi.yml
  format: yaml
  label: Modash YouTube API
  slug: modash-io-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-youtube-api-openapi.yml
- filename: modash-io-youtube-raw-data-api-openapi.yml
  format: yaml
  label: Modash YouTube Raw Data API
  slug: modash-io-youtube-raw-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-youtube-raw-data-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Modash Authentication
name_suffix: Authentication
oauth_flows: []
overview: Modash secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Modash
provider_slug: modash-io
scheme_count: 1
schemes:
- alternatives:
  - access_token body parameter
  - access_token query parameter
  bearerFormat: token
  description: 'Please enter token in following format: Bearer \<APIToken\>'
  name: accessToken
  scheme: bearer
  sources:
  - openapi/modash-io-discovery-api-openapi.yml
  - openapi/modash-io-raw-api-openapi.yml
  type: http
slug: modash-io-authentication
source_filename: modash-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.modash.io/index.html.md\n- https://help.modash.io/en/articles/14035513-api-overview-and-getting-started\nsummary:\n  types:\n  - http\nschemes:\n- name: accessToken\n  type: http\n  scheme: bearer\n  bearerFormat: token\n  description: 'Please enter token in following format: Bearer \\<APIToken\\>'\n  sources:\n  - openapi/modash-io-discovery-api-openapi.yml\n  - openapi/modash-io-raw-api-openapi.yml\n  alternatives:\n  - access_token body parameter\n  - access_token query parameter\ndocs: https://docs.modash.io/index.html#authentication\nderived_from: openapi/modash-io-discovery-api-openapi.yml, openapi/modash-io-raw-api-openapi.yml\ntoken_issuance: Copy the API key from the Developer Portal at https://marketer.modash.io/developer (requires a Modash account with an API subscription).\n"
source_yaml_url: https://artifacts.apis.io/modash-io/authentication/modash-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Influencer Marketing
- Creators
- Social Media
- Marketing
- Analytics
- MCP
---
