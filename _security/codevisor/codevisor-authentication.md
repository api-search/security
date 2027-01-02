---
anonymous_access: false
api_key_in: []
api_specs:
- filename: codevisor-openapi-generated.yml
  format: yaml
  label: Codevisor API
  slug: codevisor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codevisor/openapi/_ae-authored/codevisor-openapi-generated.yml
auth_types: []
description: Bearer token authentication using the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Codevisor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Codevisor declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Codevisor
provider_slug: codevisor
scheme_count: 1
schemes:
- evidence: "`curl http://SERVER_ADDRESS:49361/v1/projects \n  -H \"Authorization: Bearer hm_…\"`"
  header: Authorization
  how_to_obtain: Use `codevisor token` or `codevisor token --rotate` to get a connection token, or POST /v1/auth/pairing-token to issue a pairing token.
  location: header
  name: Bearer
  type: http-bearer
slug: codevisor-authentication
source_filename: codevisor-authentication.yml
source_heading: Authentication Profile
source_url: https://www.codevisor.dev/docs/authentication.md
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.codevisor.dev/docs/authentication.md\nsources:\n- https://www.codevisor.dev/docs/authentication.md\n- https://www.codevisor.dev/docs/api-reference/mcp-servers/post-mcps-by-id-oauth-start.md\n- https://www.codevisor.dev/docs/api-reference/mcp-servers/post-mcps-by-id-oauth-disconnect.md\n- https://www.codevisor.dev/docs/api-reference/authentication/post-auth-pairing-token.md\ndescription: Bearer token authentication using the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: \"`curl http://SERVER_ADDRESS:49361/v1/projects \\n  -H \\\"Authorization: Bearer hm_…\\\"`\"\n  location: header\n  header: Authorization\n  how_to_obtain: Use `codevisor token` or `codevisor token --rotate` to get a connection token, or POST /v1/auth/pairing-token to issue a pairing\n    token.\ndocs: https://www.codevisor.dev/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/codevisor/authentication/codevisor-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Coding
- Platform
- Developer Tools
- Automation
---
