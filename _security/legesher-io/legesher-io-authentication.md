---
anonymous_access: false
api_key_in: []
api_specs:
- filename: legesher-io-explain-api-openapi.yml
  format: yaml
  label: Legesher Explain API
  slug: legesher-io-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-explain-api-openapi.yml
- filename: legesher-io-health-api-openapi.yml
  format: yaml
  label: Legesher Health API
  slug: legesher-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-health-api-openapi.yml
- filename: legesher-io-languages-api-openapi.yml
  format: yaml
  label: Legesher Languages API
  slug: legesher-io-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-languages-api-openapi.yml
- filename: legesher-io-map-api-openapi.yml
  format: yaml
  label: Legesher Map API
  slug: legesher-io-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-map-api-openapi.yml
- filename: legesher-io-me-api-openapi.yml
  format: yaml
  label: Legesher Me API
  slug: legesher-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-me-api-openapi.yml
- filename: legesher-io-oauth-api-openapi.yml
  format: yaml
  label: Legesher OAuth API
  slug: legesher-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-oauth-api-openapi.yml
- filename: legesher-io-translate-api-openapi.yml
  format: yaml
  label: Legesher Translate API
  slug: legesher-io-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-translate-api-openapi.yml
- filename: legesher-io-validate-api-openapi.yml
  format: yaml
  label: Legesher Validate API
  slug: legesher-io-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legesher-io/openapi/legesher-io-validate-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Legesher Authentication
name_suffix: Authentication
oauth_flows: []
overview: Legesher declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Legesher
provider_slug: legesher-io
scheme_count: 2
schemes:
- description: Keys start with lgsh_live_ and are sent as a bearer token. Created on the keys page at app.legesher.io; shown once; Legesher stores only a hash. Keys do not expire and there is no refresh token.
  evidence: https://docs.legesher.io/api/keys/
  format: 'Authorization: Bearer <api key>'
  header: Authorization
  issuance: https://app.legesher.io
  key_prefix: lgsh_live_
  name: bearerApiKey
  scheme: bearer
  type: http
- description: A command line or editor obtains an ordinary API key for its user through the OAuth 2.0 device authorization grant; the access_token returned is an lgsh_live_ key. Revocation follows RFC 7009.
  device_authorization_endpoint: https://api.legesher.io/v1/oauth/device
  evidence: https://docs.legesher.io/api/keys/
  flow: deviceCode
  name: oauthDeviceGrant
  revocation_endpoint: https://api.legesher.io/v1/oauth/revoke
  scopes: []
  standard: RFC 8628
  token_endpoint: https://api.legesher.io/v1/oauth/token
  type: oauth2
  verification_uri: https://app.legesher.io/device
slug: legesher-io-authentication
source_filename: legesher-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Legesher authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.legesher.io/api/keys/\ndocs: https://docs.legesher.io/api/keys/\nnote: The OpenAPI document declares no securitySchemes; the profile below is read from the Keys and sign-in guide and the reference overview.\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer <api key>'\n  key_prefix: lgsh_live_\n  description: Keys start with lgsh_live_ and are sent as a bearer token. Created on the keys page at app.legesher.io; shown once; Legesher stores only a hash. Keys do not expire and there is no refresh token.\n  issuance: https://app.legesher.io\n  evidence: https://docs.legesher.io/api/keys/\n- name: oauthDeviceGrant\n  type: oauth2\n  flow: deviceCode\n  standard: RFC 8628\n  device_authorization_endpoint: https://api.legesher.io/v1/oauth/device\n  token_endpoint: https://api.legesher.io/v1/oauth/token\n  revocation_endpoint:\
  \ https://api.legesher.io/v1/oauth/revoke\n  verification_uri: https://app.legesher.io/device\n  description: A command line or editor obtains an ordinary API key for its user through the OAuth 2.0 device authorization grant; the access_token returned is an lgsh_live_ key. Revocation follows RFC 7009.\n  scopes: []\n  evidence: https://docs.legesher.io/api/keys/\nanonymous_access:\n  routes:\n  - /v1/health\n  - /v1/languages\n  - /v1/languages/{lang}/terms\n  trial_routes:\n  - /v1/translate\n  - /v1/translate/snippet\n  - /v1/validate\n  - /v1/explain\n  note: /v1/health and the /v1/languages* listing need no key. Translate, snippet, validate and explain also answer a caller without a key, on a small anonymous trial. /v1/me requires a key; /v1/map and enhanced translation require a paid plan.\n  evidence: https://docs.legesher.io/api/reference/\n"
source_yaml_url: https://artifacts.apis.io/legesher-io/authentication/legesher-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Programming Language
- Localization
- Internationalization
- Python
- Developer Tools
- Education
- MCP
- Translation
---
