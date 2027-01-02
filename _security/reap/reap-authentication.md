---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reap-openapi-generated.yml
  format: yaml
  label: Reap API
  slug: reap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reap/openapi/_ae-authored/reap-openapi-generated.yml
auth_types: []
description: All API requests require authentication using an API key.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Reap Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reap declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Reap
provider_slug: reap
scheme_count: 1
schemes:
- evidence: 'Include your API key as a Bearer token in the `Authorization` header:'
  header: Authorization
  how_to_obtain: Create and revoke your project's API keys in the dashboard, and set each key's scopes and IP allowlist there.
  location: header
  name: Bearer
  type: http-bearer
slug: reap-authentication
source_filename: reap-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.reap.global/api-reference/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.reap.global/api-reference/authentication.md\nsources:\n- https://docs.reap.global/api-reference/authentication.md\n- https://docs.reap.global/compliance/kyc/sumsub-token-sharing.md\n- https://docs.reap.global/api-reference/crypto-withdrawals/mint-signing-payload.md\n- https://docs.reap.global/api-reference/webhooks/rotate-signing-secret.md\ndescription: All API requests require authentication using an API key.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Include your API key as a Bearer token in the `Authorization` header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create and revoke your project's API keys in the dashboard, and set each key's scopes and IP allowlist there.\ndocs: https://docs.reap.global/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/reap/authentication/reap-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Finance
- Stablecoins
- Payments
---
