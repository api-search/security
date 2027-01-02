---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fd-odds-api-api-openapi.json
  format: json
  label: FD Odds API API
  slug: fd-odds-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fd-odds-api/openapi/_original/fd-odds-api-api-openapi.json
auth_types: []
description: Authentication is performed by including your API key in the `x-api-key` header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FD Odds API Authentication
name_suffix: Authentication
oauth_flows: []
overview: FD Odds API declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: FD Odds API
provider_slug: fd-odds-api
scheme_count: 1
schemes:
- evidence: Base URL https://api.fdoddsapi.com , with your key in the x-api-key header.
  header: x-api-key
  how_to_obtain: Create a free key on the signup page; the key is displayed on the page after submission.
  location: header
  name: apiKey
  type: apiKey
slug: fd-odds-api-authentication
source_filename: fd-odds-api-authentication.yml
source_heading: Authentication Profile
source_url: https://fdoddsapi.com/signup/
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://fdoddsapi.com/signup/\nsources:\n- https://fdoddsapi.com/signup/\ndescription: Authentication is performed by including your API key in the `x-api-key` header.\nschemes:\n- type: apiKey\n  name: apiKey\n  evidence: Base URL https://api.fdoddsapi.com , with your key in the x-api-key header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a free key on the signup page; the key is displayed on the page after submission.\ndocs: https://fdoddsapi.com/signup/\n"
source_yaml_url: https://artifacts.apis.io/fd-odds-api/authentication/fd-odds-api-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Odds
- Sportsbook
- FanDuel
---
