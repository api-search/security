---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xdataapi-io-api-openapi.json
  format: json
  label: xdataapi.io API API
  slug: xdataapi-io-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdataapi-io/openapi/_original/xdataapi-io-api-openapi.json
auth_types: []
description: Authentication uses an API key that can be sent either in the `x-api-key` header or as a Bearer token in the `Authorization` header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: XDataAPI.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: XDataAPI.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: XDataAPI.io
provider_slug: xdataapi-io
scheme_count: 2
schemes:
- evidence: 'Send it in the `x-api-key` header, or as `Authorization: Bearer xd_live_...`.'
  header: x-api-key
  how_to_obtain: Sign in at https://xdataapi.io/dashboard with your email and create a key.
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'Send it in the `x-api-key` header, or as `Authorization: Bearer xd_live_...`.'
  header: Authorization
  how_to_obtain: Sign in at https://xdataapi.io/dashboard with your email and create a key.
  location: header
  name: Authorization
  type: http-bearer
slug: xdataapi-io-authentication
source_filename: xdataapi-io-authentication.yml
source_heading: Authentication Profile
source_url: https://xdataapi.io/docs/authentication.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://xdataapi.io/docs/authentication.md\nsources:\n- https://xdataapi.io/docs/authentication.md\n- https://xdataapi.io/docs/authentication\n- https://xdataapi.io/docs/index.md\n- https://xdataapi.io/docs\ndescription: Authentication uses an API key that can be sent either in the `x-api-key` header or as a Bearer token in the `Authorization` header.\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'Send it in the `x-api-key` header, or as `Authorization: Bearer xd_live_...`.'\n  location: header\n  header: x-api-key\n  how_to_obtain: Sign in at https://xdataapi.io/dashboard with your email and create a key.\n- type: http-bearer\n  name: Authorization\n  evidence: 'Send it in the `x-api-key` header, or as `Authorization: Bearer xd_live_...`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in at https://xdataapi.io/dashboard with your email and create\
  \ a key.\ndocs: https://xdataapi.io/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/xdataapi-io/authentication/xdataapi-io-authentication.yml
summary_line: 2 schemes
tags:
- read-only API
- Twitter Data
- Credit Pricing
---
