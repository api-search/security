---
anonymous_access: false
api_key_in: []
api_specs:
- filename: smarterdata-account-api-openapi.yml
  format: yaml
  label: Smarter Data Account API
  slug: smarterdata-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-account-api-openapi.yml
- filename: smarterdata-companies-api-openapi.yml
  format: yaml
  label: Smarter Data Companies API
  slug: smarterdata-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-companies-api-openapi.yml
- filename: smarterdata-contacts-api-openapi.yml
  format: yaml
  label: Smarter Data Contacts API
  slug: smarterdata-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-contacts-api-openapi.yml
- filename: smarterdata-live-api-openapi.yml
  format: yaml
  label: Smarter Data Live API
  slug: smarterdata-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-live-api-openapi.yml
- filename: smarterdata-size-api-openapi.yml
  format: yaml
  label: Smarter Data Size API
  slug: smarterdata-size-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-size-api-openapi.yml
- filename: smarterdata-verify-and-crawl-api-openapi.yml
  format: yaml
  label: Smarter Data Verify and crawl API
  slug: smarterdata-verify-and-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarterdata/openapi/smarterdata-verify-and-crawl-api-openapi.yml
auth_types: []
description: Authentication uses an API key sent in a request header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Smarter Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: Smarter Data declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Smarter Data
provider_slug: smarterdata
scheme_count: 1
schemes:
- evidence: 'Send x-api-key: sk_live_… on every call.'
  header: x-api-key
  how_to_obtain: Create a key in the console at smarterdata.ai/app.
  location: header
  name: x-api-key
  type: apiKey
slug: smarterdata-authentication
source_filename: smarterdata-authentication.yml
source_heading: Authentication Profile
source_url: https://smarterdata.ai/docs/#quickstart
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://smarterdata.ai/docs/#quickstart\nsources:\n- https://smarterdata.ai/docs/#quickstart\n- https://smarterdata.ai/docs/#mcp\ndescription: Authentication uses an API key sent in a request header.\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'Send x-api-key: sk_live_… on every call.'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a key in the console at smarterdata.ai/app.\nnote: Only the GET /healthz endpoint is open; all other endpoints require the x-api-key header.\ndocs: https://smarterdata.ai/docs/#quickstart\n"
source_yaml_url: https://artifacts.apis.io/smarterdata/authentication/smarterdata-authentication.yml
summary_line: 1 scheme
tags:
- Data
- Business
- US
- Local
---
