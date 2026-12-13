---
anonymous_access: false
api_key_in: []
api_specs:
- filename: streamrank-io-catalog-api-openapi.yml
  format: yaml
  label: StreamRank Catalog API
  slug: streamrank-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamrank-io/openapi/streamrank-io-catalog-api-openapi.yml
- filename: streamrank-io-channel-charts-api-openapi.yml
  format: yaml
  label: StreamRank Channel Charts API
  slug: streamrank-io-channel-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamrank-io/openapi/streamrank-io-channel-charts-api-openapi.yml
- filename: streamrank-io-channels-api-openapi.yml
  format: yaml
  label: StreamRank Channels API
  slug: streamrank-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamrank-io/openapi/streamrank-io-channels-api-openapi.yml
- filename: streamrank-io-charts-api-openapi.yml
  format: yaml
  label: StreamRank Charts API
  slug: streamrank-io-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamrank-io/openapi/streamrank-io-charts-api-openapi.yml
- filename: streamrank-io-titles-api-openapi.yml
  format: yaml
  label: StreamRank Titles API
  slug: streamrank-io-titles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamrank-io/openapi/streamrank-io-titles-api-openapi.yml
- filename: streamrank-io-trending-api-openapi.yml
  format: yaml
  label: StreamRank Trending API
  slug: streamrank-io-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamrank-io/openapi/streamrank-io-trending-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: StreamRank Authentication
name_suffix: Authentication
oauth_flows: []
overview: StreamRank secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: StreamRank
provider_slug: streamrank-io
scheme_count: 1
schemes:
- bearerFormat: API key
  description: sk_live_… or sk_test_…. Omit the header to use the sample scope.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/streamrank-io-openapi.json
  type: http
slug: streamrank-io-authentication
source_filename: streamrank-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/streamrank-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: sk_live_… or sk_test_…. Omit the header to use the sample scope.\n  sources:\n  - openapi/streamrank-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/streamrank-io/authentication/streamrank-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Streaming
- Data
---
