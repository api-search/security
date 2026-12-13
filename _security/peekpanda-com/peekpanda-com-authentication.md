---
anonymous_access: false
api_key_in: []
api_specs:
- filename: peekpanda-com-openapi-generated.yml
  format: yaml
  label: PeekPanda API
  slug: peekpanda-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peekpanda-com/openapi/_ae-authored/peekpanda-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for PeekPanda
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PeekPanda Authentication
name_suffix: Authentication
oauth_flows: []
overview: PeekPanda declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PeekPanda
provider_slug: peekpanda-com
scheme_count: 2
schemes:
- evidence: Send a PeekPanda API credential in the Authorization header.
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: OAuth lets a client sign in to PeekPanda and receive an access token for the MCP resource.
  name: OAuth
  type: oauth2
slug: peekpanda-com-authentication
source_filename: peekpanda-com-authentication.yml
source_heading: Authentication Profile
source_url: https://peekpanda.com/docs/api-keys.md
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://peekpanda.com/docs/api-keys.md\nsources:\n- https://peekpanda.com/docs/api-keys.md\n- https://peekpanda.com/docs/mcp-oauth.md\n- https://peekpanda.com/docs/authentication.md\n- https://peekpanda.com/docs/api-keys\ndescription: Authentication schemes for PeekPanda\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Send a PeekPanda API credential in the Authorization header.\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth\n  evidence: OAuth lets a client sign in to PeekPanda and receive an access token for the MCP resource.\ndocs: https://peekpanda.com/docs/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/peekpanda-com/authentication/peekpanda-com-authentication.yml
summary_line: 2 schemes
tags:
- Ads Data
- Keyword Research
- Viral Content
- Revenue Estimates
---
