---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Milkman Authentication
name_suffix: Authentication
oauth_flows: []
overview: Milkman declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Milkman
provider_slug: milkman
scheme_count: 1
schemes:
- evidence: supports oauth2 password-grant, client-credential grant and authorization-code grant
  flows:
  - password-grant
  - client-credential grant
  - authorization-code grant
  how_to_obtain: The actual value of the key will be retrieved and cached from an authorization server.
  name: oauth-authentication
  type: oauth2
slug: milkman-authentication
source_filename: milkman-authentication.yml
source_heading: Authentication Profile
source_url: https://milkman.dev/blog/2021/04/27/oauth-support-arrived/
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://milkman.dev/blog/2021/04/27/oauth-support-arrived/\nsources:\n- https://milkman.dev/blog/2021/04/27/oauth-support-arrived/\n- https://milkman.dev/docs/plugins/authentication/\n- https://milkman.dev/docs/development/setup/\nschemes:\n- type: oauth2\n  name: oauth-authentication\n  evidence: supports oauth2 password-grant, client-credential grant and authorization-code grant\n  flows:\n  - password-grant\n  - client-credential grant\n  - authorization-code grant\n  how_to_obtain: The actual value of the key will be retrieved and cached from an authorization server.\ndocs: https://milkman.dev/blog/2021/04/27/oauth-support-arrived/\n"
source_yaml_url: https://artifacts.apis.io/milkman/authentication/milkman-authentication.yml
summary_line: 1 scheme
tags:
- API Client
- Cassandra
- Desktop Application
- GraphQL
- gRPC
- HTTP Client
- JDBC
- MCP
- Open Source
- Socket.IO
- WebSocket
---
