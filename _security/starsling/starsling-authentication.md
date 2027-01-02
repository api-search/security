---
anonymous_access: false
api_key_in: []
api_specs:
- filename: starsling-openapi-generated.yml
  format: yaml
  label: StarSling API
  slug: starsling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsling/openapi/_ae-authored/starsling-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: StarSling Authentication
name_suffix: Authentication
oauth_flows: []
overview: StarSling declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: StarSling
provider_slug: starsling
scheme_count: 2
schemes:
- description: Bearer token, as stored by `sling login` at ~/.config/sling/credentials.
  docs: https://docs.starsling.dev/api/credentials#bearer-token
  header: Authorization
  in: header
  name: bearer
  scheme: bearer
  type: http
- client_id: sling
  description: 'OAuth 2.0 Device Authorization Grant per RFC 8628: POST /api/auth/device/code with client_id "sling" and a space-separated scope list, then POST /api/auth/device/token to exchange the device code.'
  device_authorization_endpoint: https://runners.starsling.dev/api/auth/device/code
  docs: https://docs.starsling.dev/api/authentication/request-device-code
  flow: deviceCode
  name: device-authorization
  token_endpoint: https://runners.starsling.dev/api/auth/device/token
  type: oauth2
slug: starsling-authentication
source_filename: starsling-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.starsling.dev/api/credentials\ndocs: https://docs.starsling.dev/api/credentials\nsummary: Every control-plane endpoint except GET /api/info requires a bearer token in the Authorization header. Tokens are obtained through an OAuth 2.0 Device Authorization Grant (RFC 8628) used by `sling login`, which stores the session at ~/.config/sling/credentials. Missing/expired credentials return 401 UNAUTHENTICATED; a valid credential lacking a named scope returns 403 INSUFFICIENT_SCOPE.\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: Bearer token, as stored by `sling login` at ~/.config/sling/credentials.\n  docs: https://docs.starsling.dev/api/credentials#bearer-token\n- name: device-authorization\n  type: oauth2\n  flow: deviceCode\n  description: 'OAuth 2.0 Device Authorization Grant per RFC 8628: POST /api/auth/device/code with client_id \"sling\" and a\
  \ space-separated scope list, then POST /api/auth/device/token to exchange the device code.'\n  device_authorization_endpoint: https://runners.starsling.dev/api/auth/device/code\n  token_endpoint: https://runners.starsling.dev/api/auth/device/token\n  client_id: sling\n  docs: https://docs.starsling.dev/api/authentication/request-device-code\nunauthenticated_operations:\n- GET /api/info\n"
source_yaml_url: https://artifacts.apis.io/starsling/authentication/starsling-authentication.yml
summary_line: 2 schemes
tags:
- Company
- CI/CD
- GitHub Actions
- Continuous Integration
- Runners
- DevOps
- Developer Tools
- AI Agents
---
