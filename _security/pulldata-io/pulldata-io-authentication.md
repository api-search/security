---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pulldata-io-openapi-generated.yml
  format: yaml
  label: Pulldata API
  slug: pulldata-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulldata-io/openapi/_ae-authored/pulldata-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pulldata Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pulldata declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pulldata
provider_slug: pulldata-io
scheme_count: 2
schemes:
- evidence: 'Pass your key as a Bearer token in the Authorization HTTP header for every API request: Authorization: Bearer pd_live_YOUR_API_KEY'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'Send your key as x-api-key: pdk_live_... without a Bearer prefix.'
  header: x-api-key
  location: header
  name: x-api-key
  type: apiKey
slug: pulldata-io-authentication
source_filename: pulldata-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.pulldata.io/docs/quickstart
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.pulldata.io/docs/quickstart\nsources:\n- https://www.pulldata.io/docs/quickstart\n- https://www.pulldata.io/docs/mcp/setup\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Pass your key as a Bearer token in the Authorization HTTP header for every API request: Authorization: Bearer pd_live_YOUR_API_KEY'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: x-api-key\n  evidence: 'Send your key as x-api-key: pdk_live_... without a Bearer prefix.'\n  location: header\n  header: x-api-key\nnote: No OAuth2 authentication schemes are documented on the provided pages.\ndocs: https://www.pulldata.io/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/pulldata-io/authentication/pulldata-io-authentication.yml
summary_line: 2 schemes
tags:
- Data Extraction
- No-Code
- Lead Generation
- Web Scraping
---
