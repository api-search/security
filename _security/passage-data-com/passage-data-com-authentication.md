---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: passage-data-com-audit-api-openapi.yml
  format: yaml
  label: Passage Data Audit API
  slug: passage-data-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-audit-api-openapi.yml
- filename: passage-data-com-certificate-api-openapi.yml
  format: yaml
  label: Passage Data Certificate API
  slug: passage-data-com-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-certificate-api-openapi.yml
- filename: passage-data-com-check-api-openapi.yml
  format: yaml
  label: Passage Data Check API
  slug: passage-data-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-check-api-openapi.yml
- filename: passage-data-com-cite-api-openapi.yml
  format: yaml
  label: Passage Data Cite API
  slug: passage-data-com-cite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-cite-api-openapi.yml
- filename: passage-data-com-designations-api-openapi.yml
  format: yaml
  label: Passage Data Designations API
  slug: passage-data-com-designations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-designations-api-openapi.yml
- filename: passage-data-com-dmr-api-openapi.yml
  format: yaml
  label: Passage Data Dmr API
  slug: passage-data-com-dmr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-dmr-api-openapi.yml
- filename: passage-data-com-dwc-api-openapi.yml
  format: yaml
  label: Passage Data Dwc API
  slug: passage-data-com-dwc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-dwc-api-openapi.yml
- filename: passage-data-com-export-api-openapi.yml
  format: yaml
  label: Passage Data Export API
  slug: passage-data-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-export-api-openapi.yml
- filename: passage-data-com-exposure-api-openapi.yml
  format: yaml
  label: Passage Data Exposure API
  slug: passage-data-com-exposure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-exposure-api-openapi.yml
- filename: passage-data-com-fetch-api-openapi.yml
  format: yaml
  label: Passage Data Fetch API
  slug: passage-data-com-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-fetch-api-openapi.yml
- filename: passage-data-com-limits-api-openapi.yml
  format: yaml
  label: Passage Data Limits API
  slug: passage-data-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-limits-api-openapi.yml
- filename: passage-data-com-permits-api-openapi.yml
  format: yaml
  label: Passage Data Permits API
  slug: passage-data-com-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-permits-api-openapi.yml
- filename: passage-data-com-search-api-openapi.yml
  format: yaml
  label: Passage Data Search API
  slug: passage-data-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-search-api-openapi.yml
- filename: passage-data-com-sources-api-openapi.yml
  format: yaml
  label: Passage Data Sources API
  slug: passage-data-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-sources-api-openapi.yml
- filename: passage-data-com-verify-api-openapi.yml
  format: yaml
  label: Passage Data Verify API
  slug: passage-data-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passage-data-com/openapi/passage-data-com-verify-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Passage Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: Passage Data secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Passage Data
provider_slug: passage-data-com
scheme_count: 2
schemes:
- description: An account key (pdk_...) made at https://passage-data.com/?keys, or an app's OAuth access token (pdo_...).
  name: accountKey
  scheme: bearer
  sources:
  - openapi/passage-data-com-openapi.json
  type: http
- description: The same account key, in its own header.
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/passage-data-com-openapi.json
  type: apiKey
slug: passage-data-com-authentication
source_filename: passage-data-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/passage-data-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: accountKey\n  type: http\n  scheme: bearer\n  description: An account key (pdk_...) made at https://passage-data.com/?keys, or an app's\n    OAuth access token (pdo_...).\n  sources:\n  - openapi/passage-data-com-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: The same account key, in its own header.\n  sources:\n  - openapi/passage-data-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/passage-data-com/authentication/passage-data-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Ecology
- Data Management
- Biodiversity
- Conservation
---
