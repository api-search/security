---
anonymous_access: false
api_key_in: []
api_specs:
- filename: masterset-io-openapi.yml
  format: yaml
  label: MasterSet API
  slug: masterset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masterset-io/openapi/masterset-io-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MasterSet Authentication
name_suffix: Authentication
oauth_flows: []
overview: MasterSet declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MasterSet
provider_slug: masterset-io
scheme_count: 1
schemes:
- header: Authorization
  in: header
  key_prefix: ms_live_
  name: bearer
  notes:
  - Requests with ?api_key= are refused
  - Up to 5 active keys per account
  - GET /meta and /sample/ need no key
  scheme: bearer
  type: http
slug: masterset-io-authentication
source_filename: masterset-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: searched\nsource: https://masterset.io/developers/docs/authentication.md\ndocs: https://masterset.io/developers/docs/authentication.md\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  key_prefix: ms_live_\n  in: header\n  header: Authorization\n  notes:\n  - Requests with ?api_key= are refused\n  - Up to 5 active keys per account\n  - GET /meta and /sample/ need no key\n"
source_yaml_url: https://artifacts.apis.io/masterset-io/authentication/masterset-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Pokémon
- TCG
- Data
- Collectibles
---
