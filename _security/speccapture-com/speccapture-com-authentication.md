---
anonymous_access: false
api_key_in: []
api_specs:
- filename: speccapture-com-openapi-generated.yml
  format: yaml
  label: SpecCapture API
  slug: speccapture-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speccapture-com/openapi/_ae-authored/speccapture-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SpecCapture Authentication
name_suffix: Authentication
oauth_flows: []
overview: SpecCapture declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SpecCapture
provider_slug: speccapture-com
scheme_count: 1
schemes:
- evidence: "Every request carries an API key as a bearer token: \nAuthorization : Bearer sc_live_..."
  header: Authorization
  location: header
  name: API key
  type: apiKey
slug: speccapture-com-authentication
source_filename: speccapture-com-authentication.yml
source_heading: Authentication Profile
source_url: https://speccapture.com/docs/api-keys/
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://speccapture.com/docs/api-keys/\nsources:\n- https://speccapture.com/docs/api-keys/\n- https://speccapture.com/docs/api/operations/list-the-workspaces-api-keys/\n- https://speccapture.com/docs/api/operations/get-an-api-key/\n- https://speccapture.com/docs/api-keys/\nschemes:\n- type: apiKey\n  name: API key\n  evidence: \"Every request carries an API key as a bearer token: \\nAuthorization : Bearer sc_live_...\"\n  location: header\n  header: Authorization\ndocs: https://speccapture.com/docs/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/speccapture-com/authentication/speccapture-com-authentication.yml
summary_line: 1 scheme
tags:
- Engineering Drawings
- Parts lists
---
