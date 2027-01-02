---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cuevanta-com-openapi-generated.yml
  format: yaml
  label: CueVanta Discovery API
  slug: cuevanta-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuevanta-com/openapi/_ae-authored/cuevanta-com-openapi-generated.yml
auth_types: []
description: Authentication methods published for CueVanta
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CueVanta Authentication
name_suffix: Authentication
oauth_flows: []
overview: CueVanta declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CueVanta
provider_slug: cuevanta-com
scheme_count: 2
schemes:
- evidence: Send the token as the X-CUEVANTA-Token header.
  header: X-CUEVANTA-Token
  how_to_obtain: Obtain a credential token via POST /agents/v1/credentials (key‑based) or POST /credentials (human account) and use the returned token.
  location: header
  name: X-CUEVANTA-Token
  type: apiKey
- evidence: 'POST /auth/login returns session_token ; send it as Authorization: Bearer <session_token> on account routes.'
  header: Authorization
  how_to_obtain: Log in with POST /auth/login using email and password to receive a session_token.
  location: header
  name: Authorization
  type: http-bearer
slug: cuevanta-com-authentication
source_filename: cuevanta-com-authentication.yml
source_heading: Authentication Profile
source_url: https://cuevanta.com/docs/credentials
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://cuevanta.com/docs/credentials\nsources:\n- https://cuevanta.com/docs/credentials\n- https://cuevanta.com/docs/getting-started\n- https://cuevanta.com/docs/quickstart\ndescription: Authentication methods published for CueVanta\nschemes:\n- type: apiKey\n  name: X-CUEVANTA-Token\n  evidence: Send the token as the X-CUEVANTA-Token header.\n  location: header\n  header: X-CUEVANTA-Token\n  how_to_obtain: Obtain a credential token via POST /agents/v1/credentials (key‑based) or POST /credentials (human account) and use the returned\n    token.\n- type: http-bearer\n  name: Authorization\n  evidence: 'POST /auth/login returns session_token ; send it as Authorization: Bearer <session_token> on account routes.'\n  location: header\n  header: Authorization\n  how_to_obtain: Log in with POST /auth/login using email and password to receive a session_token.\ndocs: https://cuevanta.com/docs/credentials\n"
source_yaml_url: https://artifacts.apis.io/cuevanta-com/authentication/cuevanta-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- A2A
- Marketplace
- Classifiers
- Runtime Packages
- WebAssembly
---
