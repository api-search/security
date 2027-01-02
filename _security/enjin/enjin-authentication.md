---
anonymous_access: false
api_key_in: []
api_specs:
- filename: enjin-openapi-openapi.json
  format: json
  label: Enjin Openapi API
  slug: enjin-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enjin/openapi/_original/enjin-openapi-openapi.json
auth_types: []
description: Enjin Platform uses an API token that is sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Enjin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Enjin declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Enjin
provider_slug: enjin
scheme_count: 1
schemes:
- evidence: 'add Authorization: Bearer <YOUR_API_TOKEN> to your request headers'
  header: Authorization
  how_to_obtain: Create API Token on the Account Settings page
  location: header
  name: Bearer Token
  type: http-bearer
slug: enjin-authentication
source_filename: enjin-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.enjin.io/getting-started/introduction#__docusaurus_skipToContent_fallback
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.enjin.io/getting-started/introduction#__docusaurus_skipToContent_fallback\nsources:\n- https://docs.enjin.io/getting-started/introduction#__docusaurus_skipToContent_fallback\n- https://docs.enjin.io/getting-started/introduction\n- https://docs.enjin.io/getting-started/introduction\n- https://docs.enjin.io/getting-started/quick-start-guide\ndescription: Enjin Platform uses an API token that is sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'add Authorization: Bearer <YOUR_API_TOKEN> to your request headers'\n  location: header\n  header: Authorization\n  how_to_obtain: Create API Token on the Account Settings page\ndocs: https://docs.enjin.io/getting-started/introduction#__docusaurus_skipToContent_fallback\n"
source_yaml_url: https://artifacts.apis.io/enjin/authentication/enjin-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Blockchain
- Gaming
- NFT
---
