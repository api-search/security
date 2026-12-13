---
anonymous_access: false
api_key_in: []
api_specs:
- filename: searchstack-dev-openapi-generated.yml
  format: yaml
  label: Search Stack API
  slug: searchstack-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchstack-dev/openapi/_ae-authored/searchstack-dev-openapi-generated.yml
auth_types: []
description: Authentication methods as documented on Search Stack.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Search Stack Authentication
name_suffix: Authentication
oauth_flows: []
overview: Search Stack declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Search Stack
provider_slug: searchstack-dev
scheme_count: 1
schemes:
- evidence: An API key lets your code do what you do in the console — create, update and delete records, add fields , use the rest of the API — without a person signing in.
  header: X-API-Key
  how_to_obtain: Create an API key in the console under Developers → API Keys.
  location: header
  name: API Key
  type: apiKey
slug: searchstack-dev-authentication
source_filename: searchstack-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://searchstack.dev/reference/api-keys
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://searchstack.dev/reference/api-keys\nsources:\n- https://searchstack.dev/reference/api-keys\n- https://searchstack.dev/reference/credentials\ndescription: Authentication methods as documented on Search Stack.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: An API key lets your code do what you do in the console — create, update and delete records, add fields , use the rest of the API\n    — without a person signing in.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create an API key in the console under Developers → API Keys.\ndocs: https://searchstack.dev/reference/api-keys\n"
source_yaml_url: https://artifacts.apis.io/searchstack-dev/authentication/searchstack-dev-authentication.yml
summary_line: 1 scheme
tags:
- Search
- Data
- Platform
---
