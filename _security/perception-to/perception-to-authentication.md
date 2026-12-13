---
anonymous_access: false
api_key_in: []
api_specs:
- filename: perception-to-brains-api-openapi.yml
  format: yaml
  label: Perception Brains API
  slug: perception-to-brains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-brains-api-openapi.yml
- filename: perception-to-channel-volume-api-openapi.yml
  format: yaml
  label: Perception Channel Volume API
  slug: perception-to-channel-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-channel-volume-api-openapi.yml
- filename: perception-to-cohorts-api-openapi.yml
  format: yaml
  label: Perception Cohorts API
  slug: perception-to-cohorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-cohorts-api-openapi.yml
- filename: perception-to-evadometer-api-openapi.yml
  format: yaml
  label: Perception Evadometer API
  slug: perception-to-evadometer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-evadometer-api-openapi.yml
- filename: perception-to-fear-greed-index-api-openapi.yml
  format: yaml
  label: Perception Fear Greed Index API
  slug: perception-to-fear-greed-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-fear-greed-index-api-openapi.yml
- filename: perception-to-feed-api-openapi.yml
  format: yaml
  label: Perception Feed API
  slug: perception-to-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-feed-api-openapi.yml
- filename: perception-to-grouped-data-api-openapi.yml
  format: yaml
  label: Perception Grouped Data API
  slug: perception-to-grouped-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-grouped-data-api-openapi.yml
- filename: perception-to-health-api-openapi.yml
  format: yaml
  label: Perception Health API
  slug: perception-to-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-health-api-openapi.yml
- filename: perception-to-index-api-openapi.yml
  format: yaml
  label: Perception Index API
  slug: perception-to-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-index-api-openapi.yml
- filename: perception-to-indices-api-openapi.yml
  format: yaml
  label: Perception Indices API
  slug: perception-to-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-indices-api-openapi.yml
- filename: perception-to-intelligence-api-openapi.yml
  format: yaml
  label: Perception Intelligence API
  slug: perception-to-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-intelligence-api-openapi.yml
- filename: perception-to-sentiment-metrics-api-openapi.yml
  format: yaml
  label: Perception Sentiment Metrics API
  slug: perception-to-sentiment-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-sentiment-metrics-api-openapi.yml
- filename: perception-to-spaces-api-openapi.yml
  format: yaml
  label: Perception Spaces API
  slug: perception-to-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-spaces-api-openapi.yml
- filename: perception-to-transparency-index-api-openapi.yml
  format: yaml
  label: Perception Transparency Index API
  slug: perception-to-transparency-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-transparency-index-api-openapi.yml
- filename: perception-to-trends-api-openapi.yml
  format: yaml
  label: Perception Trends API
  slug: perception-to-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-trends-api-openapi.yml
- filename: perception-to-workflow-runs-api-openapi.yml
  format: yaml
  label: Perception Workflow Runs API
  slug: perception-to-workflow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-workflow-runs-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Perception Authentication
name_suffix: Authentication
oauth_flows: []
overview: Perception secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Perception
provider_slug: perception-to
scheme_count: 1
schemes:
- description: API key as Bearer token. Keys start with 'pcp_'. Get yours at https://app.perception.to/app/settings/integrations
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/perception-to-openapi.json
  type: http
slug: perception-to-authentication
source_filename: perception-to-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/perception-to-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key as Bearer token. Keys start with 'pcp_'. Get yours at https://app.perception.to/app/settings/integrations\n  sources:\n  - openapi/perception-to-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/perception-to/authentication/perception-to-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Digital Assets
- Research
- Finance
- Strategy
- Advisory
---
