---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scalelist-com-agent-api-openapi.yml
  format: yaml
  label: Scalelist Agent API
  slug: scalelist-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalelist-com/openapi/scalelist-com-agent-api-openapi.yml
- filename: scalelist-com-zeroclick-api-openapi.yml
  format: yaml
  label: Scalelist Zeroclick API
  slug: scalelist-com-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalelist-com/openapi/scalelist-com-zeroclick-api-openapi.yml
auth_types: []
description: Scalelist REST API uses an API key passed in the X-Api-Key header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Scalelist Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scalelist declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Scalelist
provider_slug: scalelist-com
scheme_count: 1
schemes:
- evidence: 'REST API: api.scalelist.com, `X-Api-Key` header, async bulk endpoints with webhooks.'
  header: X-Api-Key
  how_to_obtain: Obtain an API key from your Scalelist account and include it in the X-Api-Key request header.
  location: header
  name: apiKey
  type: apiKey
slug: scalelist-com-authentication
source_filename: scalelist-com-authentication.yml
source_heading: Authentication Profile
source_url: https://app.scalelist.com/auth/password-reset
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://app.scalelist.com/auth/password-reset\nsources:\n- https://app.scalelist.com/auth/password-reset\n- https://app.scalelist.com/auth/login\ndescription: Scalelist REST API uses an API key passed in the X-Api-Key header.\nschemes:\n- type: apiKey\n  name: apiKey\n  evidence: 'REST API: api.scalelist.com, `X-Api-Key` header, async bulk endpoints with webhooks.'\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Obtain an API key from your Scalelist account and include it in the X-Api-Key request header.\ndocs: https://app.scalelist.com/auth/password-reset\n"
source_yaml_url: https://artifacts.apis.io/scalelist-com/authentication/scalelist-com-authentication.yml
summary_line: 1 scheme
tags:
- Lead Generation
- Artificial Intelligence
- B2B Data
- Email Verification
- Software-as-a-Service
---
