---
anonymous_access: false
api_key_in: []
api_specs:
- filename: snaphost-ai-openapi-generated.yml
  format: yaml
  label: SnapHost API
  slug: snaphost-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaphost-ai/openapi/_ae-authored/snaphost-ai-openapi-generated.yml
auth_types: []
description: SnapHost uses API tokens sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SnapHost Authentication
name_suffix: Authentication
oauth_flows: []
overview: SnapHost declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SnapHost
provider_slug: snaphost-ai
scheme_count: 1
schemes:
- evidence: 'curl https://app.snaphost.ai/api/v1/workspaces \ -H "Authorization: Bearer $SNAPHOST_TOKEN"'
  header: Authorization
  how_to_obtain: Create a token under your account settings and copy the value.
  location: header
  name: Bearer token
  type: http-bearer
slug: snaphost-ai-authentication
source_filename: snaphost-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://snaphost.ai/docs/api-tokens
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://snaphost.ai/docs/api-tokens\nsources:\n- https://snaphost.ai/docs/api-tokens\n- https://snaphost.ai/docs/quickstart\n- https://snaphost.ai/docs/connect\ndescription: SnapHost uses API tokens sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'curl https://app.snaphost.ai/api/v1/workspaces \\ -H \"Authorization: Bearer $SNAPHOST_TOKEN\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token under your account settings and copy the value.\ndocs: https://snaphost.ai/docs/api-tokens\n"
source_yaml_url: https://artifacts.apis.io/snaphost-ai/authentication/snaphost-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Private Link
- Sharing
- Software-as-a-Service
- No Auth
---
