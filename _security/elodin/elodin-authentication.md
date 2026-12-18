---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Elodin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Elodin declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Elodin
provider_slug: elodin
scheme_count: 2
schemes:
- applies_to: Elodin DB gRPC API (elodin.db.v1)
  description: 'The endpoint is unauthenticated by default. When the server starts with --grpc-auth-token TOKEN , application RPCs and reflection require this metadata: authorization: Bearer TOKEN Invalid or missing credentials return UNAUTHENTICATED . Health checking remains unauthenticated.'
  in: grpc metadata (authorization)
  name: grpc-bearer-token
  scheme: bearer
  transport: The server uses plaintext HTTP/2; bind it to loopback or a trusted network, or terminate TLS in deployment infrastructure.
  type: http
- applies_to: elodin CLI cloud commands (upload, runs)
  description: Browser login uses authorization code + PKCE and a temporary loopback callback. For SSH/headless terminals, --device prints a verification URL and code.
  docs: https://docs.elodin.systems/reference/elodin-cli/
  flows:
  - authorizationCode-pkce
  - deviceCode
  name: elodin-cli-login
  note: No scopes are documented.
  type: oauth2
slug: elodin-authentication
source_filename: elodin-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.elodin.systems/reference/grpc-client/\ndocs: https://docs.elodin.systems/reference/grpc-client/\nsummary: 'Elodin DB''s self-hosted gRPC endpoint is unauthenticated by default; starting the server with --grpc-auth-token TOKEN requires \"authorization: Bearer TOKEN\" metadata on application RPCs and reflection. The elodin CLI''s cloud commands (login, upload, runs) use an OAuth browser flow with PKCE or a device flow.'\nschemes:\n- name: grpc-bearer-token\n  type: http\n  scheme: bearer\n  in: grpc metadata (authorization)\n  applies_to: Elodin DB gRPC API (elodin.db.v1)\n  description: \"The endpoint is unauthenticated by default. When the server starts with --grpc-auth-token TOKEN , application RPCs and reflection require this metadata: authorization: Bearer TOKEN Invalid or missing credentials return UNAUTHENTICATED . Health checking remains unauthenticated.\"\n  transport: \"The server uses plaintext HTTP/2;\
  \ bind it to loopback or a trusted network, or terminate TLS in deployment infrastructure.\"\n- name: elodin-cli-login\n  type: oauth2\n  flows: [authorizationCode-pkce, deviceCode]\n  applies_to: elodin CLI cloud commands (upload, runs)\n  description: \"Browser login uses authorization code + PKCE and a temporary loopback callback. For SSH/headless terminals, --device prints a verification URL and code.\"\n  docs: https://docs.elodin.systems/reference/elodin-cli/\n  note: No scopes are documented.\n"
source_yaml_url: https://artifacts.apis.io/elodin/authentication/elodin-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Aerospace
- Simulation
- Drones
- Satellites
- Autonomous Systems
- Flight Software
- Robotics
---
