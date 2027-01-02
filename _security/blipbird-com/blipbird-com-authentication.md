---
anonymous_access: false
api_key_in: []
api_specs:
- filename: blipbird-com-account-api-openapi.yml
  format: yaml
  label: Blipbird Account API
  slug: blipbird-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blipbird-com/openapi/blipbird-com-account-api-openapi.yml
- filename: blipbird-com-agent-sign-up-api-openapi.yml
  format: yaml
  label: Blipbird Agent sign-up API
  slug: blipbird-com-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blipbird-com/openapi/blipbird-com-agent-sign-up-api-openapi.yml
- filename: blipbird-com-x-api-openapi.yml
  format: yaml
  label: Blipbird X API
  slug: blipbird-com-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blipbird-com/openapi/blipbird-com-x-api-openapi.yml
auth_types: []
description: Authentication methods for Blipbird API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Blipbird Authentication
name_suffix: Authentication
oauth_flows: []
overview: Blipbird declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Blipbird
provider_slug: blipbird-com
scheme_count: 1
schemes:
- evidence: Calls to `/v1` operations carry an API key in the `Authorization` header.
  header: Authorization
  how_to_obtain: Create keys in the console on the API keys page; a key is shown once after creation.
  location: header
  name: API key
  type: http-bearer
slug: blipbird-com-authentication
source_filename: blipbird-com-authentication.yml
source_heading: Authentication Profile
source_url: https://blipbird.com/docs/authentication.md
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://blipbird.com/docs/authentication.md\nsources:\n- https://blipbird.com/docs/authentication.md\n- https://blipbird.com/docs/agent-sign-up/keys.md\n- https://blipbird.com/docs/authentication\n- https://blipbird.com/zh/docs/authentication\ndescription: Authentication methods for Blipbird API\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: Calls to `/v1` operations carry an API key in the `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys in the console on the API keys page; a key is shown once after creation.\ndocs: https://blipbird.com/docs/authentication.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/blipbird-com/authentication/blipbird-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Social Media
- X
- Search
- Free Tier
---
