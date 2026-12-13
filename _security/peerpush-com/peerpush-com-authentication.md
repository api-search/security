---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: peerpush-com-alternatives-api-openapi.yml
  format: yaml
  label: PeerPush Alternatives API
  slug: peerpush-com-alternatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-alternatives-api-openapi.yml
- filename: peerpush-com-compare-api-openapi.yml
  format: yaml
  label: PeerPush Compare API
  slug: peerpush-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-compare-api-openapi.yml
- filename: peerpush-com-discovery-api-openapi.yml
  format: yaml
  label: PeerPush Discovery API
  slug: peerpush-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-discovery-api-openapi.yml
- filename: peerpush-com-products-api-openapi.yml
  format: yaml
  label: PeerPush Products API
  slug: peerpush-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-products-api-openapi.yml
- filename: peerpush-com-taxonomy-api-openapi.yml
  format: yaml
  label: PeerPush Taxonomy API
  slug: peerpush-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-taxonomy-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: PeerPush Authentication
name_suffix: Authentication
oauth_flows: []
overview: PeerPush secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PeerPush
provider_slug: peerpush-com
scheme_count: 2
schemes:
- description: Send your PeerPush API key in the X-PeerPush-Api-Key header. Create a free key at /user/api-keys.
  in: header
  name: ApiKeyHeader
  parameter: X-PeerPush-Api-Key
  sources:
  - openapi/peerpush-com-openapi.yml
  type: apiKey
- description: 'Send your PeerPush API key as the api_key query parameter. Responses authenticated this way are returned with Cache-Control: no-store.'
  in: query
  name: ApiKeyQuery
  parameter: api_key
  sources:
  - openapi/peerpush-com-openapi.yml
  type: apiKey
slug: peerpush-com-authentication
source_filename: peerpush-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/peerpush-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-PeerPush-Api-Key\n  description: Send your PeerPush API key in the X-PeerPush-Api-Key header. Create a free key\n    at /user/api-keys.\n  sources:\n  - openapi/peerpush-com-openapi.yml\n- name: ApiKeyQuery\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: 'Send your PeerPush API key as the api_key query parameter. Responses authenticated\n    this way are returned with Cache-Control: no-store.'\n  sources:\n  - openapi/peerpush-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/peerpush-com/authentication/peerpush-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Discovery
- Artificial Intelligence
- Directory
- Platform
- Community
---
