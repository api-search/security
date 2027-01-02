---
anonymous_access: false
api_key_in: []
api_specs:
- filename: parsagon-openapi-generated.yml
  format: yaml
  label: Parsagon API
  slug: parsagon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsagon/openapi/_ae-authored/parsagon-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Parsagon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Parsagon declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Parsagon
provider_slug: parsagon
scheme_count: 2
schemes:
- format: Token <api_key>
  id: token
  in: header
  name: Authorization
  quote: Include your API key in the `Authorization` HTTP header, prefixed with `Token` and a space
  type: apiKey
- id: x-api-key
  in: header
  name: X-API-KEY
  quote: Alternatively, pass your API key in the `X-API-KEY` header without a prefix
  type: apiKey
slug: parsagon-authentication
source_filename: parsagon-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Parsagon authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://docs.parsagon.io/api-reference/introduction.md\ndocs: https://docs.parsagon.io/api-reference/introduction.md\nschemes:\n- id: token\n  type: apiKey\n  in: header\n  name: Authorization\n  format: 'Token <api_key>'\n  quote: Include your API key in the `Authorization` HTTP header, prefixed with `Token` and a space\n- id: x-api-key\n  type: apiKey\n  in: header\n  name: X-API-KEY\n  quote: Alternatively, pass your API key in the `X-API-KEY` header without a prefix\nkey_management: You can view and manage your API key by logging into Parsagon and visiting your settings page (https://parsagon.io/settings).\nnote: All requests must be authenticated using an API key. You only need one of the two headers. No OAuth is documented.\n"
source_yaml_url: https://artifacts.apis.io/parsagon/authentication/parsagon-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Policy Intelligence
- Government Data
- Legislation
- Regulatory Monitoring
- Public Affairs
- Artificial Intelligence
- Compliance
---
