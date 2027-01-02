---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sunculture2-openapi-generated.yml
  format: yaml
  label: SunCulture AMT Backend API
  slug: sunculture2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunculture2/openapi/_ae-authored/sunculture2-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SunCulture Authentication
name_suffix: Authentication
oauth_flows: []
overview: SunCulture declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: SunCulture
provider_slug: sunculture2
scheme_count: 3
schemes:
- bearerFormat: JWT
  evidence: 'Most endpoints require JWT authentication. Include the token in the Authorization header: Authorization: Bearer <token>'
  header: Authorization
  name: bearerJWT
  scheme: bearer
  source: https://docs.sunculture.io/docs/amt/api-reference
  token_issuance: POST /auth/login with email and password (documented, not called)
  token_lifetime_note: Appears in the sample local-development .env on the Getting Started page; not stated as the production lifetime.
  token_lifetime_source: https://docs.sunculture.io/docs/amt/getting-started
  token_lifetime_text: JWT_EXPIRES_IN=7d
  type: http
- evidence: Google OAuth integration; GET /auth/google
  name: googleOAuth
  note: Sign-in via Google as an identity provider; no scopes, authorization or token URLs are published.
  source: https://docs.sunculture.io/docs/amt/architecture
  type: oauth2
- evidence: API key authentication for external services
  name: apiKeyExternal
  note: Header/parameter name and which endpoints accept it are not documented.
  source: https://docs.sunculture.io/docs/amt/architecture
  type: apiKey
slug: sunculture2-authentication
source_filename: sunculture2-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.sunculture.io/docs/amt/api-reference\ndocs: https://docs.sunculture.io/docs/amt/api-reference\nname: SunCulture AMT Backend API authentication\nnote: The generated OpenAPI declares no securitySchemes; this profile is read from the docs. The docs pages describe the scheme; no auth endpoint was called (probe-safety rules).\nschemes:\n- name: bearerJWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  header: Authorization\n  evidence: \"Most endpoints require JWT authentication. Include the token in the Authorization header: Authorization: Bearer <token>\"\n  source: https://docs.sunculture.io/docs/amt/api-reference\n  token_issuance: POST /auth/login with email and password (documented, not called)\n  token_lifetime_text: \"JWT_EXPIRES_IN=7d\"\n  token_lifetime_source: https://docs.sunculture.io/docs/amt/getting-started\n  token_lifetime_note: Appears in the sample local-development .env on the Getting Started\
  \ page; not stated as the production lifetime.\n- name: googleOAuth\n  type: oauth2\n  evidence: 'Google OAuth integration; GET /auth/google'\n  source: https://docs.sunculture.io/docs/amt/architecture\n  note: Sign-in via Google as an identity provider; no scopes, authorization or token URLs are published.\n- name: apiKeyExternal\n  type: apiKey\n  evidence: \"API key authentication for external services\"\n  source: https://docs.sunculture.io/docs/amt/architecture\n  note: Header/parameter name and which endpoints accept it are not documented.\nauthorization:\n  model: RBAC\n  evidence: \"Role-based access control (RBAC)\"\n  source: https://docs.sunculture.io/docs/amt/architecture\n  roles_published: false\n"
source_yaml_url: https://artifacts.apis.io/sunculture2/authentication/sunculture2-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Solar Energy
- Agriculture
- Irrigation
- Off-Grid
- Climate
- Kenya
---
