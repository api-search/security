---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usemuro-com-openapi-generated.yml
  format: yaml
  label: Muro API
  slug: usemuro-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemuro-com/openapi/_ae-authored/usemuro-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for Muro API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Muro Authentication
name_suffix: Authentication
oauth_flows: []
overview: Muro declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Muro
provider_slug: usemuro-com
scheme_count: 1
schemes:
- evidence: 'Send the key on every request to https://mcp.usemuro.com/mcp : Authorization : Bearer muro_sk_…'
  header: Authorization
  how_to_obtain: Create a key in app.usemuro.com → Settings → API keys.
  location: header
  name: API Key
  type: http-bearer
slug: usemuro-com-authentication
source_filename: usemuro-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.usemuro.com/auth/api-keys/
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.usemuro.com/auth/api-keys/\nsources:\n- https://docs.usemuro.com/auth/api-keys/\n- https://docs.usemuro.com/start/quickstart/\ndescription: Authentication schemes for Muro API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Send the key on every request to https://mcp.usemuro.com/mcp : Authorization : Bearer muro_sk_…'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in app.usemuro.com → Settings → API keys.\nnote: OAuth flows are mentioned but not detailed on the pages; therefore they are omitted.\ndocs: https://docs.usemuro.com/auth/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/usemuro-com/authentication/usemuro-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Paint
- Visualizer
- Colors
- Developers
---
