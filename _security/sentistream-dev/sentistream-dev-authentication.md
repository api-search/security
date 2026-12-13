---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: sentistream-dev-account-api-openapi.yml
  format: yaml
  label: SentiStream Account API
  slug: sentistream-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-account-api-openapi.yml
- filename: sentistream-dev-analyze-api-openapi.yml
  format: yaml
  label: SentiStream Analyze API
  slug: sentistream-dev-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-analyze-api-openapi.yml
- filename: sentistream-dev-collections-and-alerts-api-openapi.yml
  format: yaml
  label: SentiStream Collections and alerts API
  slug: sentistream-dev-collections-and-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-collections-and-alerts-api-openapi.yml
- filename: sentistream-dev-coverage-and-status-api-openapi.yml
  format: yaml
  label: SentiStream Coverage and status API
  slug: sentistream-dev-coverage-and-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-coverage-and-status-api-openapi.yml
- filename: sentistream-dev-insiders-api-openapi.yml
  format: yaml
  label: SentiStream Insiders API
  slug: sentistream-dev-insiders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-insiders-api-openapi.yml
- filename: sentistream-dev-market-api-openapi.yml
  format: yaml
  label: SentiStream Market API
  slug: sentistream-dev-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-market-api-openapi.yml
- filename: sentistream-dev-news-api-openapi.yml
  format: yaml
  label: SentiStream News API
  slug: sentistream-dev-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-news-api-openapi.yml
- filename: sentistream-dev-polymarket-api-openapi.yml
  format: yaml
  label: SentiStream Polymarket API
  slug: sentistream-dev-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-polymarket-api-openapi.yml
- filename: sentistream-dev-social-api-openapi.yml
  format: yaml
  label: SentiStream Social API
  slug: sentistream-dev-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-social-api-openapi.yml
- filename: sentistream-dev-stream-api-openapi.yml
  format: yaml
  label: SentiStream Stream API
  slug: sentistream-dev-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-stream-api-openapi.yml
- filename: sentistream-dev-tickers-api-openapi.yml
  format: yaml
  label: SentiStream Tickers API
  slug: sentistream-dev-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-tickers-api-openapi.yml
- filename: sentistream-dev-trending-api-openapi.yml
  format: yaml
  label: SentiStream Trending API
  slug: sentistream-dev-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-trending-api-openapi.yml
- filename: sentistream-dev-webhooks-api-openapi.yml
  format: yaml
  label: SentiStream Webhooks API
  slug: sentistream-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SentiStream Authentication
name_suffix: Authentication
oauth_flows: []
overview: SentiStream secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SentiStream
provider_slug: sentistream-dev
scheme_count: 1
schemes:
- description: 'You create your key on your account page and see it once: `LSP-` and an upper-case UUID. Replace it there if it leaks; the old key stops working within a minute. Keys are never accepted in a URL (10.1, D-479).'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/sentistream-dev-openapi.yaml
  type: apiKey
slug: sentistream-dev-authentication
source_filename: sentistream-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/sentistream-dev-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'You create your key on your account page and see it once: `LSP-` and an upper-case\n    UUID. Replace it there if it leaks; the old key stops working within a minute. Keys are\n    never accepted in a URL (10.1, D-479).'\n  sources:\n  - openapi/sentistream-dev-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/sentistream-dev/authentication/sentistream-dev-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Sentiment
- Finance
- Data
---
