---
anonymous_access: false
api_key_in: []
api_specs:
- filename: datarecord-io-category-api-api-openapi.yml
  format: yaml
  label: DataRecord Category API
  slug: datarecord-io-category-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-category-api-api-openapi.yml
- filename: datarecord-io-changes-api-openapi.yml
  format: yaml
  label: DataRecord Changes API
  slug: datarecord-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-changes-api-openapi.yml
- filename: datarecord-io-datarecord-api-api-openapi.yml
  format: yaml
  label: DataRecord DataRecord API
  slug: datarecord-io-datarecord-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-datarecord-api-api-openapi.yml
- filename: datarecord-io-datasets-api-openapi.yml
  format: yaml
  label: DataRecord Datasets API
  slug: datarecord-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-datasets-api-openapi.yml
- filename: datarecord-io-demo-api-openapi.yml
  format: yaml
  label: DataRecord Demo API
  slug: datarecord-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-demo-api-openapi.yml
- filename: datarecord-io-export-api-openapi.yml
  format: yaml
  label: DataRecord Export API
  slug: datarecord-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-export-api-openapi.yml
- filename: datarecord-io-history-api-openapi.yml
  format: yaml
  label: DataRecord History API
  slug: datarecord-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-history-api-openapi.yml
- filename: datarecord-io-meta-api-openapi.yml
  format: yaml
  label: DataRecord Meta API
  slug: datarecord-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-meta-api-openapi.yml
- filename: datarecord-io-search-api-openapi.yml
  format: yaml
  label: DataRecord Search API
  slug: datarecord-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-search-api-openapi.yml
- filename: datarecord-io-stats-api-openapi.yml
  format: yaml
  label: DataRecord Stats API
  slug: datarecord-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-stats-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DataRecord Authentication
name_suffix: Authentication
oauth_flows: []
overview: DataRecord secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: DataRecord
provider_slug: datarecord-io
scheme_count: 1
schemes:
- description: Send the key as a bearer token. Keys are created and revoked in the account; only a hash is stored. Without an Authorization header only the demo is served; an invalid, unknown or revoked key returns 401 on every /v1/ path except /v1/stats.
  key_management: https://datarecord.io/account
  name: bearer
  scheme: bearer
  sources:
  - openapi/datarecord-io-openapi.yml
  type: http
slug: datarecord-io-authentication
source_filename: datarecord-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://datarecord.io/docs/authentication\n- openapi/datarecord-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/datarecord-io-openapi.yml\n  description: Send the key as a bearer token. Keys are created and revoked in the account; only a hash is stored. Without an Authorization header only the demo is served; an invalid, unknown or revoked key returns 401 on every /v1/ path except /v1/stats.\n  key_management: https://datarecord.io/account\ndocs: https://datarecord.io/docs/authentication\nanonymous_access:\n  allowed: true\n  scope: demo endpoints only (samples and a fixed example search response)\n"
source_yaml_url: https://artifacts.apis.io/datarecord-io/authentication/datarecord-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Web Data
- Datasets
- Price Data
- Job Postings
- Real Estate
- MCP
- Data Marketplace
---
