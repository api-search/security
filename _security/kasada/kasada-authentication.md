---
anonymous_access: false
api_key_in: []
auth_types: []
description: Kasada authentication uses bearer tokens presented in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kasada Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kasada declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Kasada
provider_slug: kasada
scheme_count: 1
schemes:
- evidence: 'Present credentials as `Authorization: Bearer <credential>` on protected API requests.'
  header: Authorization
  how_to_obtain: Obtain a credential (access token) by registering via the agent auth endpoint (`https://www.kasada.io/.well-known/agent/auth`) with an appropriate identity assertion or anonymously, then use the returned token.
  location: header
  name: Bearer
  type: http-bearer
slug: kasada-authentication
source_filename: kasada-authentication.yml
source_heading: Authentication Profile
source_url: https://www.kasada.io/auth.md
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.kasada.io/auth.md\nsources:\n- https://www.kasada.io/auth.md\ndescription: Kasada authentication uses bearer tokens presented in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Present credentials as `Authorization: Bearer <credential>` on protected API requests.'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a credential (access token) by registering via the agent auth endpoint (`https://www.kasada.io/.well-known/agent/auth`)\n    with an appropriate identity assertion or anonymously, then use the returned token.\nnote: The documentation does not specify any OAuth flow URLs, scopes beyond `resources:search`, or alternative credential locations.\ndocs: https://www.kasada.io/auth.md\n"
source_yaml_url: https://artifacts.apis.io/kasada/authentication/kasada-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security
- Bot Protection
- API Protection
- Fraud Prevention
---
