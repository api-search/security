---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hiringsai-com-openapi-generated.yml
  format: yaml
  label: HiringsAI API
  slug: hiringsai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hiringsai-com/openapi/_ae-authored/hiringsai-com-openapi-generated.yml
auth_types:
- http-bearer
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: HiringsAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: HiringsAI secures its APIs with http-bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: HiringsAI
provider_slug: hiringsai-com
scheme_count: 1
schemes:
- evidence: 'Create an app with POST /api/v1/apps to get one, then send it as Authorization: Bearer hk_... .'
  header: Authorization
  how_to_obtain: Create an app via POST /api/v1/apps to receive an API key prefixed with hk_
  location: header
  name: Bearer
  type: http-bearer
slug: hiringsai-com-authentication
source_filename: hiringsai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://hiringsai.com/developers/authentication/
source_yaml: "generated: '2026-12-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://hiringsai.com/developers/authentication/\nsources:\n- https://hiringsai.com/developers/authentication/\n- https://hiringsai.com/developers/quickstart/\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Create an app with POST /api/v1/apps to get one, then send it as Authorization: Bearer hk_... .'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an app via POST /api/v1/apps to receive an API key prefixed with hk_\nnote: Public routes require no authentication; only account routes use the Bearer token.\ndocs: https://hiringsai.com/developers/authentication/\n"
source_yaml_url: https://artifacts.apis.io/hiringsai-com/authentication/hiringsai-com-authentication.yml
summary_line: http-bearer · 1 scheme
tags:
- AI
- Automation
- Developer Tools
- Free Tools
- Productivity
---
