---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rstream-io-authentication-api-openapi.yml
  format: yaml
  label: rstream Authentication API
  slug: rstream-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-authentication-api-openapi.yml
- filename: rstream-io-credentials-api-openapi.yml
  format: yaml
  label: rstream Credentials API
  slug: rstream-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-credentials-api-openapi.yml
- filename: rstream-io-identity-api-openapi.yml
  format: yaml
  label: rstream Identity API
  slug: rstream-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-identity-api-openapi.yml
- filename: rstream-io-members-api-openapi.yml
  format: yaml
  label: rstream Members API
  slug: rstream-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-members-api-openapi.yml
- filename: rstream-io-observability-api-openapi.yml
  format: yaml
  label: rstream Observability API
  slug: rstream-io-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-observability-api-openapi.yml
- filename: rstream-io-packages-api-openapi.yml
  format: yaml
  label: rstream Packages API
  slug: rstream-io-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-packages-api-openapi.yml
- filename: rstream-io-plans-api-openapi.yml
  format: yaml
  label: rstream Plans API
  slug: rstream-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-plans-api-openapi.yml
- filename: rstream-io-projects-api-openapi.yml
  format: yaml
  label: rstream Projects API
  slug: rstream-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-projects-api-openapi.yml
- filename: rstream-io-status-api-openapi.yml
  format: yaml
  label: rstream Status API
  slug: rstream-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-status-api-openapi.yml
- filename: rstream-io-tokens-api-openapi.yml
  format: yaml
  label: rstream Tokens API
  slug: rstream-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-tokens-api-openapi.yml
- filename: rstream-io-turn-api-openapi.yml
  format: yaml
  label: rstream Turn API
  slug: rstream-io-turn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-turn-api-openapi.yml
- filename: rstream-io-usage-api-openapi.yml
  format: yaml
  label: rstream Usage API
  slug: rstream-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-usage-api-openapi.yml
- filename: rstream-io-webhooks-api-openapi.yml
  format: yaml
  label: rstream Webhooks API
  slug: rstream-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-webhooks-api-openapi.yml
- filename: rstream-io-workspaces-api-openapi.yml
  format: yaml
  label: rstream Workspaces API
  slug: rstream-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-workspaces-api-openapi.yml
auth_types: []
description: Authentication methods for rstream HTTP tunnels as documented.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: rstream Authentication
name_suffix: Authentication
oauth_flows: []
overview: rstream declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: rstream
provider_slug: rstream-io
scheme_count: 3
schemes:
- evidence: 'The first request sends the token in the Authorization: Bearer header, which the Engine consumes before forwarding.'
  header: Authorization
  location: header
  name: Authorization
  type: http-bearer
- evidence: A published tunnel also accepts the reserved rstream.token query parameter.
  location: query
  name: rstream.token
  type: apiKey
- evidence: mTLS authenticates the client during the TLS handshake before the HTTP request reaches the upstream service.
  location: tls
  name: client certificate
  type: mtls
slug: rstream-io-authentication
source_filename: rstream-io-authentication.yml
source_heading: Authentication Profile
source_url: https://rstream.io/docs/tunnels/http-tunnels/authentication
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rstream.io/docs/tunnels/http-tunnels/authentication\nsources:\n- https://rstream.io/docs/tunnels/http-tunnels/authentication\n- https://rstream.io/docs/security/authentication\n- https://rstream.io/docs/security/tokens\n- https://rstream.io/docs/security/fine-grained-tokens\ndescription: Authentication methods for rstream HTTP tunnels as documented.\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'The first request sends the token in the Authorization: Bearer header, which the Engine consumes before forwarding.'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: rstream.token\n  evidence: A published tunnel also accepts the reserved rstream.token query parameter.\n  location: query\n- type: mtls\n  name: client certificate\n  evidence: mTLS authenticates the client during the TLS handshake before the HTTP request reaches the upstream\
  \ service.\n  location: tls\nnote: Other mechanisms such as rstream Auth (browser session cookie) are mentioned but not described with concrete header or URL details, so they\n  are omitted.\ndocs: https://rstream.io/docs/tunnels/http-tunnels/authentication\n"
source_yaml_url: https://artifacts.apis.io/rstream-io/authentication/rstream-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Connectivity
- ZeroTrust
- Tunneling
- EdgeSecurity
---
