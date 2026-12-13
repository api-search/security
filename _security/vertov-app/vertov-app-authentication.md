---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vertov-app-openapi-generated.yml
  format: yaml
  label: Vertov API
  slug: vertov-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertov-app/openapi/_ae-authored/vertov-app-openapi-generated.yml
auth_types: []
description: Authentication methods for Vertov MCP API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vertov Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vertov declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vertov
provider_slug: vertov-app
scheme_count: 1
schemes:
- evidence: Signing in with OAuth needs a full Vertov account, so a guest signs up first; the Free plan is enough.
  name: Vertov OAuth
  type: oauth2
slug: vertov-app-authentication
source_filename: vertov-app-authentication.yml
source_heading: Authentication Profile
source_url: https://vertov.app/docs/mcp
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vertov.app/docs/mcp\nsources:\n- https://vertov.app/docs/mcp\ndescription: Authentication methods for Vertov MCP API\nschemes:\n- type: oauth2\n  name: Vertov OAuth\n  evidence: Signing in with OAuth needs a full Vertov account, so a guest signs up first; the Free plan is enough.\ndocs: https://vertov.app/docs/mcp\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/vertov-app/authentication/vertov-app-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Screen Recorder
- Artificial Intelligence
- Collaboration
- Video
---
