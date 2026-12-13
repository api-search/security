---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: scoopkit-dev-auth-api-openapi.yml
  format: yaml
  label: Scoopkit Auth API
  slug: scoopkit-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-auth-api-openapi.yml
- filename: scoopkit-dev-demo-api-openapi.yml
  format: yaml
  label: Scoopkit Demo API
  slug: scoopkit-dev-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-demo-api-openapi.yml
- filename: scoopkit-dev-events-api-openapi.yml
  format: yaml
  label: Scoopkit Events API
  slug: scoopkit-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-events-api-openapi.yml
- filename: scoopkit-dev-health-api-openapi.yml
  format: yaml
  label: Scoopkit Health API
  slug: scoopkit-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-health-api-openapi.yml
- filename: scoopkit-dev-search-api-openapi.yml
  format: yaml
  label: Scoopkit Search API
  slug: scoopkit-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-search-api-openapi.yml
- filename: scoopkit-dev-taxonomy-api-openapi.yml
  format: yaml
  label: Scoopkit Taxonomy API
  slug: scoopkit-dev-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-taxonomy-api-openapi.yml
- filename: scoopkit-dev-webhooks-api-openapi.yml
  format: yaml
  label: Scoopkit Webhooks API
  slug: scoopkit-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Scoopkit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scoopkit secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Scoopkit
provider_slug: scoopkit-dev
scheme_count: 1
schemes:
- in: header
  name: APIKeyHeader
  parameter: X-Api-Key
  sources:
  - openapi/openapi.json
  - openapi/scoopkit-dev-openapi.json
  type: apiKey
slug: scoopkit-dev-authentication
source_filename: scoopkit-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/openapi.json, openapi/scoopkit-dev-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/openapi.json\n  - openapi/scoopkit-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/scoopkit-dev/authentication/scoopkit-dev-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- News
- Event
- Open Source
---
