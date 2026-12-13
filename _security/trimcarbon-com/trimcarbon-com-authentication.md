---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trimcarbon-com-account-api-openapi.yml
  format: yaml
  label: TrimCarbon Account API
  slug: trimcarbon-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimcarbon-com/openapi/trimcarbon-com-account-api-openapi.yml
- filename: trimcarbon-com-offsets-api-openapi.yml
  format: yaml
  label: TrimCarbon Offsets API
  slug: trimcarbon-com-offsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trimcarbon-com/openapi/trimcarbon-com-offsets-api-openapi.yml
auth_types: []
description: Authentication - TrimCarbon API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TrimCarbon Authentication
name_suffix: Authentication
oauth_flows: []
overview: TrimCarbon declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TrimCarbon
provider_slug: trimcarbon-com
scheme_count: 1
schemes:
- evidence: 'Send your key as a bearer token on every request: Authorization: Bearer tc_live…'
  header: Authorization
  how_to_obtain: Create an API key in the developer portal; the key prefix indicates live (tc_live_…) or test (tc_test_…) mode.
  location: header
  name: Bearer token
  type: http-bearer
slug: trimcarbon-com-authentication
source_filename: trimcarbon-com-authentication.yml
source_heading: Authentication Profile
source_url: https://trimcarbon.com/docs/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://trimcarbon.com/docs/authentication\nsources:\n- https://trimcarbon.com/docs/authentication\n- https://trimcarbon.com/docs/fr/authentication\n- https://trimcarbon.com/docs/de/authentication\n- https://trimcarbon.com/docs/pt/authentication\ndescription: Authentication - TrimCarbon API\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Send your key as a bearer token on every request: Authorization: Bearer tc_live…'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the developer portal; the key prefix indicates live (tc_live_…) or test (tc_test_…) mode.\nnote: No OAuth2 flows are described on the pages. 1 extracted row(s) were dropped because their quote was not on the page.\ndocs: https://trimcarbon.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/trimcarbon-com/authentication/trimcarbon-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Aviation
- Carbon Offset
- Pilot Tools
---
