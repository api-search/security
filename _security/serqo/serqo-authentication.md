---
anonymous_access: false
api_key_in: []
api_specs:
- filename: serqo-openapi.yml
  format: yaml
  label: Serqo Search API
  slug: serqo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serqo/openapi/serqo-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Serqo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Serqo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Serqo
provider_slug: serqo
scheme_count: 1
schemes:
- evidence: Every request uses an API key in the x-api-key header.
  header: x-api-key
  how_to_obtain: Create an account with an email verification code, Google or GitHub, then create a key in the console. The full key is shown once.
  key_scope: A key belongs to one account and uses that account's credit balance and rate limit.
  location: header
  name: apiKeyHeader
  type: apiKey
slug: serqo-authentication
source_filename: serqo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://serqo.io/docs/authentication\n- openapi/serqo-openapi.yml\nschemes:\n- type: apiKey\n  name: apiKeyHeader\n  location: header\n  header: x-api-key\n  evidence: Every request uses an API key in the x-api-key header.\n  how_to_obtain: Create an account with an email verification code, Google or GitHub, then create a key in the console. The full key is shown\n    once.\n  key_scope: A key belongs to one account and uses that account's credit balance and rate limit.\nunauthenticated_operations:\n- productHealth\nfailure: 401 UNAUTHORIZED for a missing, invalid, revoked or expired key\ndocs: https://serqo.io/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/serqo/authentication/serqo-authentication.yml
summary_line: 1 scheme
tags:
- Search
- SERP
- Google
- Bing
- Autocomplete
- Trends
- SEO
- AI Agents
---
