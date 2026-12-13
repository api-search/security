---
anonymous_access: false
api_key_in: []
api_specs:
- filename: context7-add-api-openapi.yml
  format: yaml
  label: Context7 Add API
  slug: context7-add-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-add-api-openapi.yml
- filename: context7-context-api-openapi.yml
  format: yaml
  label: Context7 Context API
  slug: context7-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-context-api-openapi.yml
- filename: context7-libs-api-openapi.yml
  format: yaml
  label: Context7 Libs API
  slug: context7-libs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-libs-api-openapi.yml
- filename: context7-policies-api-openapi.yml
  format: yaml
  label: Context7 Policies API
  slug: context7-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-policies-api-openapi.yml
- filename: context7-refresh-api-openapi.yml
  format: yaml
  label: Context7 Refresh API
  slug: context7-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-refresh-api-openapi.yml
- filename: context7-add-library-api-openapi.yml
  format: yaml
  label: Context7 Add Library API
  slug: context7-add-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-add-library-api-openapi.yml
- filename: context7-ask-api-openapi.yml
  format: yaml
  label: Context7 Ask API
  slug: context7-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-ask-api-openapi.yml
- filename: context7-metrics-api-openapi.yml
  format: yaml
  label: Context7 Metrics API
  slug: context7-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-metrics-api-openapi.yml
- filename: context7-search-api-openapi.yml
  format: yaml
  label: Context7 Search API
  slug: context7-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-search-api-openapi.yml
- filename: context7-usage-api-openapi.yml
  format: yaml
  label: Context7 Usage API
  slug: context7-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/context7/openapi/context7-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Context7 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Context7 secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Context7
provider_slug: context7
scheme_count: 1
schemes:
- name: BearerAuth
  scheme: bearer
  sources:
  - openapi/context7-openapi.yml
  type: http
slug: context7-authentication
source_filename: context7-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/context7-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/context7-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/context7/authentication/context7-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Context
- Documentation
- LLM
- MCP
---
