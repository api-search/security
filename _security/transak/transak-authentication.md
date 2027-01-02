---
anonymous_access: false
api_key_in: []
api_specs:
- filename: transak-core-openapi-generated.yml
  format: yaml
  label: Transak core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transak/openapi/_ae-authored/transak-core-openapi-generated.yml
- filename: transak-public-openapi-generated.yml
  format: yaml
  label: Transak public API
  slug: public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transak/openapi/_ae-authored/transak-public-openapi-generated.yml
- filename: transak-whitelabel-openapi-generated.yml
  format: yaml
  label: Transak whitelabel API
  slug: whitelabel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transak/openapi/_ae-authored/transak-whitelabel-openapi-generated.yml
auth_types: []
description: 'Transak supports two authentication methods: Transak Auth and Partner Auth (Auth Reliance).'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Transak Authentication
name_suffix: Authentication
oauth_flows: []
overview: Transak declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Transak
provider_slug: transak
scheme_count: 2
schemes:
- evidence: Send the access token in the `authorization` header on its own, with no `Bearer` prefix.
  header: authorization
  how_to_obtain: Obtain a user access token by calling Send User OTP and Verify User OTP endpoints.
  location: header
  name: Transak Auth
  type: apiKey
- evidence: '`x-access-token`: your Partner Access Token `x-user-identifier`: the user''s email address'
  header: x-access-token, x-user-identifier
  how_to_obtain: Obtain a Partner Access Token via Transak’s guide and use the verified user email as x-user-identifier.
  location: header
  name: Partner Auth (Auth Reliance)
  type: apiKey
slug: transak-authentication
source_filename: transak-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.transak.com/features/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.transak.com/features/authentication.md\nsources:\n- https://docs.transak.com/features/authentication.md\n- https://docs.transak.com/features/transak-auth.md\n- https://docs.transak.com/features/auth-reliance.md\n- https://docs.transak.com/guides/sandbox-credentials.md\ndescription: 'Transak supports two authentication methods: Transak Auth and Partner Auth (Auth Reliance).'\nschemes:\n- type: apiKey\n  name: Transak Auth\n  evidence: Send the access token in the `authorization` header on its own, with no `Bearer` prefix.\n  location: header\n  header: authorization\n  how_to_obtain: Obtain a user access token by calling Send User OTP and Verify User OTP endpoints.\n- type: apiKey\n  name: Partner Auth (Auth Reliance)\n  evidence: '`x-access-token`: your Partner Access Token `x-user-identifier`: the user''s email address'\n  location: header\n  header: x-access-token,\
  \ x-user-identifier\n  how_to_obtain: Obtain a Partner Access Token via Transak’s guide and use the verified user email as x-user-identifier.\nnote: No OAuth2 flows are documented for Transak authentication.\ndocs: https://docs.transak.com/features/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/transak/authentication/transak-authentication.yml
summary_line: 2 schemes
tags:
- Payments
- Crypto On-Ramp
- Crypto Off‑ramp
- KYC
- Virtual Accounts
- Web3 Infrastructure
---
