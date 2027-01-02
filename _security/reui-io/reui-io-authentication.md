---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reui-io-openapi-generated.yml
  format: yaml
  label: ReUI API
  slug: reui-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reui-io/openapi/_ae-authored/reui-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ReUI Authentication
name_suffix: Authentication
oauth_flows: []
overview: ReUI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ReUI
provider_slug: reui-io
scheme_count: 1
schemes:
- evidence: '"Authorization" : "Bearer ${REUI_LICENSE_KEY}"'
  header: Authorization
  how_to_obtain: Set REUI_LICENSE_KEY in .env.local and the client sends it as a Bearer token in the Authorization header.
  location: header
  name: Authorization
  type: http-bearer
slug: reui-io-authentication
source_filename: reui-io-authentication.yml
source_heading: Authentication Profile
source_url: https://reui.io/blocks/application/auth
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://reui.io/blocks/application/auth\nsources:\n- https://reui.io/blocks/application/auth\n- https://reui.io/docs/license-setup\n- https://reui.io/blocks/application/onboarding\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: '\"Authorization\" : \"Bearer ${REUI_LICENSE_KEY}\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Set REUI_LICENSE_KEY in .env.local and the client sends it as a Bearer token in the Authorization header.\ndocs: https://reui.io/blocks/application/auth\n"
source_yaml_url: https://artifacts.apis.io/reui-io/authentication/reui-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- UI Components
- Tailwind CSS
- MCP Server
- Open Source
---
