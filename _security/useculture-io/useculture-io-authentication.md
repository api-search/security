---
anonymous_access: false
api_key_in: []
api_specs:
- filename: useculture-io-account-api-openapi.yml
  format: yaml
  label: Culture Account API
  slug: useculture-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-account-api-openapi.yml
- filename: useculture-io-ad-libraries-api-openapi.yml
  format: yaml
  label: Culture Ad libraries API
  slug: useculture-io-ad-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-ad-libraries-api-openapi.yml
- filename: useculture-io-ads-api-openapi.yml
  format: yaml
  label: Culture Ads API
  slug: useculture-io-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-ads-api-openapi.yml
- filename: useculture-io-data-api-api-openapi.yml
  format: yaml
  label: Culture Data API
  slug: useculture-io-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-data-api-api-openapi.yml
- filename: useculture-io-facebook-api-openapi.yml
  format: yaml
  label: Culture Facebook API
  slug: useculture-io-facebook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-facebook-api-openapi.yml
- filename: useculture-io-instagram-api-openapi.yml
  format: yaml
  label: Culture Instagram API
  slug: useculture-io-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-instagram-api-openapi.yml
- filename: useculture-io-jobs-api-openapi.yml
  format: yaml
  label: Culture Jobs API
  slug: useculture-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-jobs-api-openapi.yml
- filename: useculture-io-plan-and-balance-api-openapi.yml
  format: yaml
  label: Culture Plan and balance API
  slug: useculture-io-plan-and-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-plan-and-balance-api-openapi.yml
- filename: useculture-io-projects-api-openapi.yml
  format: yaml
  label: Culture Projects API
  slug: useculture-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-projects-api-openapi.yml
- filename: useculture-io-reddit-api-openapi.yml
  format: yaml
  label: Culture Reddit API
  slug: useculture-io-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-reddit-api-openapi.yml
- filename: useculture-io-saved-api-openapi.yml
  format: yaml
  label: Culture Saved API
  slug: useculture-io-saved-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-saved-api-openapi.yml
- filename: useculture-io-shows-and-reports-api-openapi.yml
  format: yaml
  label: Culture Shows and reports API
  slug: useculture-io-shows-and-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-shows-and-reports-api-openapi.yml
- filename: useculture-io-snapchat-api-openapi.yml
  format: yaml
  label: Culture Snapchat API
  slug: useculture-io-snapchat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-snapchat-api-openapi.yml
- filename: useculture-io-threads-api-openapi.yml
  format: yaml
  label: Culture Threads API
  slug: useculture-io-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-threads-api-openapi.yml
- filename: useculture-io-tiktok-api-openapi.yml
  format: yaml
  label: Culture Tiktok API
  slug: useculture-io-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-tiktok-api-openapi.yml
- filename: useculture-io-trending-api-openapi.yml
  format: yaml
  label: Culture Trending API
  slug: useculture-io-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-trending-api-openapi.yml
- filename: useculture-io-youtube-api-openapi.yml
  format: yaml
  label: Culture YouTube API
  slug: useculture-io-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-youtube-api-openapi.yml
- filename: useculture-io-creator-api-openapi.yml
  format: yaml
  label: Culture Creator API
  slug: useculture-io-creator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-creator-api-openapi.yml
- filename: useculture-io-linked-in-api-openapi.yml
  format: yaml
  label: Culture Linked In API
  slug: useculture-io-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useculture-io/openapi/useculture-io-linked-in-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Culture Authentication
name_suffix: Authentication
oauth_flows: []
overview: Culture secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Culture
provider_slug: useculture-io
scheme_count: 1
schemes:
- bearerFormat: sk_live_<id>_<secret>
  description: An API key made in the app under Connect, API. `X-Api-Key` also works.
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/useculture-io-api-openapi.yaml
  - openapi/useculture-io-openapi.json
  type: http
slug: useculture-io-authentication
source_filename: useculture-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/useculture-io-api-openapi.yaml, openapi/useculture-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  bearerFormat: sk_live_<id>_<secret>\n  description: An API key made in the app under Connect, API. `X-Api-Key` also works.\n  sources:\n  - openapi/useculture-io-api-openapi.yaml\n  - openapi/useculture-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/useculture-io/authentication/useculture-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- AI
- Social Media
- Data API
- Advertising
- Analytics
---
