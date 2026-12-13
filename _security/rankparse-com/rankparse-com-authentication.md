---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rankparse-com-account-api-openapi.yml
  format: yaml
  label: RankParse Account API
  slug: rankparse-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-account-api-openapi.yml
- filename: rankparse-com-cross-domain-api-openapi.yml
  format: yaml
  label: RankParse Cross Domain API
  slug: rankparse-com-cross-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-cross-domain-api-openapi.yml
- filename: rankparse-com-domain-metrics-api-openapi.yml
  format: yaml
  label: RankParse Domain Metrics API
  slug: rankparse-com-domain-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-domain-metrics-api-openapi.yml
- filename: rankparse-com-link-graph-api-openapi.yml
  format: yaml
  label: RankParse Link Graph API
  slug: rankparse-com-link-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-link-graph-api-openapi.yml
- filename: rankparse-com-page-analysis-api-openapi.yml
  format: yaml
  label: RankParse Page Analysis API
  slug: rankparse-com-page-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-page-analysis-api-openapi.yml
- filename: rankparse-com-power-endpoints-api-openapi.yml
  format: yaml
  label: RankParse Power Endpoints API
  slug: rankparse-com-power-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-power-endpoints-api-openapi.yml
- filename: rankparse-com-rank-tracking-api-openapi.yml
  format: yaml
  label: RankParse Rank Tracking API
  slug: rankparse-com-rank-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-rank-tracking-api-openapi.yml
- filename: rankparse-com-stubs-api-openapi.yml
  format: yaml
  label: RankParse Stubs API
  slug: rankparse-com-stubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-stubs-api-openapi.yml
- filename: rankparse-com-system-api-openapi.yml
  format: yaml
  label: RankParse System API
  slug: rankparse-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankparse-com/openapi/rankparse-com-system-api-openapi.yml
auth_types: []
description: Authenticate to the RankParse API with an X-API-Key header, manage and rotate keys, and keep them safe.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RankParse Authentication
name_suffix: Authentication
oauth_flows: []
overview: RankParse declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RankParse
provider_slug: rankparse-com
scheme_count: 1
schemes:
- evidence: Every request to the RankParse API is authenticated with an API key sent in the X-API-Key header.
  header: X-API-Key
  how_to_obtain: Create a key in Settings → Developers → API keys on the RankParse dashboard; the key starts with rp_ and is shown once.
  location: header
  name: X-API-Key
  type: apiKey
slug: rankparse-com-authentication
source_filename: rankparse-com-authentication.yml
source_heading: Authentication Profile
source_url: https://rankparse.com/docs/authentication
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rankparse.com/docs/authentication\nsources:\n- https://rankparse.com/docs/authentication\n- https://rankparse.com/docs/endpoints/account\n- https://rankparse.com/docs/getting-started\n- https://rankparse.com/docs/endpoints\ndescription: Authenticate to the RankParse API with an X-API-Key header, manage and rotate keys, and keep them safe.\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: Every request to the RankParse API is authenticated with an API key sent in the X-API-Key header.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create a key in Settings → Developers → API keys on the RankParse dashboard; the key starts with rp_ and is shown once.\nnote: There are no OAuth flows or bearer tokens for REST calls.\ndocs: https://rankparse.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/rankparse-com/authentication/rankparse-com-authentication.yml
summary_line: 1 scheme
tags:
- SEO
- Artificial Intelligence
- Marketing
- Tools
- Analytics
---
