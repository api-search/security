---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: the-bureau-of-economic-analysis-industry-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Industry API
  slug: the-bureau-of-economic-analysis-industry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-industry-api-openapi.yml
- filename: the-bureau-of-economic-analysis-international-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis International API
  slug: the-bureau-of-economic-analysis-international-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-international-api-openapi.yml
- filename: the-bureau-of-economic-analysis-metadata-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Metadata API
  slug: the-bureau-of-economic-analysis-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-metadata-api-openapi.yml
- filename: the-bureau-of-economic-analysis-national-accounts-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis National Accounts API
  slug: the-bureau-of-economic-analysis-national-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-national-accounts-api-openapi.yml
- filename: the-bureau-of-economic-analysis-regional-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Regional API
  slug: the-bureau-of-economic-analysis-regional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-regional-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getdata-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Data API
  slug: the-bureau-of-economic-analysis-getdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getdata-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getdatasetlist-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Dataset List API
  slug: the-bureau-of-economic-analysis-getdatasetlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getdatasetlist-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getparameterlist-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Parameter List API
  slug: the-bureau-of-economic-analysis-getparameterlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getparameterlist-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getparametervalues-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Parameter Values API
  slug: the-bureau-of-economic-analysis-getparametervalues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getparametervalues-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getparametervaluesfiltered-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Parameter Values Filtered API
  slug: the-bureau-of-economic-analysis-getparametervaluesfiltered-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getparametervaluesfiltered-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: The Bureau of Economic Analysis Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Bureau of Economic Analysis secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: The Bureau of Economic Analysis
provider_slug: the-bureau-of-economic-analysis
scheme_count: 1
schemes:
- description: BEA API key obtained by registering at https://apps.bea.gov/api/signup/
  in: query
  name: ApiKeyAuth
  parameter: UserID
  sources:
  - openapi/the-bureau-of-economic-analysis-openapi.yml
  type: apiKey
slug: the-bureau-of-economic-analysis-authentication
source_filename: the-bureau-of-economic-analysis-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/the-bureau-of-economic-analysis-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - query\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: query\n  parameter: UserID\n  description: BEA API key obtained by registering at https://apps.bea.gov/api/signup/\n  sources:\n  - openapi/the-bureau-of-economic-analysis-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/the-bureau-of-economic-analysis/authentication/the-bureau-of-economic-analysis-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Economics
- Federal Government
- GDP
- National Accounts
- Open Data
- Statistics
---
