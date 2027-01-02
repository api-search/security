---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tembrica-com-account-api-openapi.yml
  format: yaml
  label: Tembrica Account API
  slug: tembrica-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-account-api-openapi.yml
- filename: tembrica-com-approvals-api-openapi.yml
  format: yaml
  label: Tembrica Approvals API
  slug: tembrica-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-approvals-api-openapi.yml
- filename: tembrica-com-billing-api-openapi.yml
  format: yaml
  label: Tembrica Billing API
  slug: tembrica-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-billing-api-openapi.yml
- filename: tembrica-com-discovery-api-openapi.yml
  format: yaml
  label: Tembrica Discovery API
  slug: tembrica-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-discovery-api-openapi.yml
- filename: tembrica-com-feedback-api-openapi.yml
  format: yaml
  label: Tembrica Feedback API
  slug: tembrica-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-feedback-api-openapi.yml
- filename: tembrica-com-files-api-openapi.yml
  format: yaml
  label: Tembrica Files API
  slug: tembrica-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-files-api-openapi.yml
- filename: tembrica-com-guide-api-openapi.yml
  format: yaml
  label: Tembrica Guide API
  slug: tembrica-com-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-guide-api-openapi.yml
- filename: tembrica-com-keys-api-openapi.yml
  format: yaml
  label: Tembrica Keys API
  slug: tembrica-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-keys-api-openapi.yml
- filename: tembrica-com-runs-api-openapi.yml
  format: yaml
  label: Tembrica Runs API
  slug: tembrica-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-runs-api-openapi.yml
- filename: tembrica-com-start-api-openapi.yml
  format: yaml
  label: Tembrica Start API
  slug: tembrica-com-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-start-api-openapi.yml
- filename: tembrica-com-tools-api-openapi.yml
  format: yaml
  label: Tembrica Tools API
  slug: tembrica-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-tools-api-openapi.yml
- filename: tembrica-com-webhooks-api-openapi.yml
  format: yaml
  label: Tembrica Webhooks API
  slug: tembrica-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-webhooks-api-openapi.yml
- filename: tembrica-com-your-account-api-openapi.yml
  format: yaml
  label: Tembrica Your account API
  slug: tembrica-com-your-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-your-account-api-openapi.yml
auth_types: []
description: Tembrica uses API keys and OAuth 2.1 flows for authentication.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tembrica Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tembrica declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tembrica
provider_slug: tembrica-com
scheme_count: 2
schemes:
- evidence: 'Send `Authorization: Bearer <token or key>` to `https://tembrica.com/v1` and `https://tembrica.com/mcp`.'
  header: Authorization
  how_to_obtain: Obtain a key via `POST https://tembrica.com/v1/start` (returns a key) or from the person’s key page.
  location: header
  name: API Key
  type: http-bearer
- evidence: 'The first call that needs an account answers `401` with `WWW-Authenticate`; follow it: OAuth 2.1, authorization code with PKCE.'
  flows:
  - authorization_code
  - device_code
  how_to_obtain: Register a client at `https://tembrica.com/oauth/register` and follow the authorization code with PKCE flow, or use the device code flow as described.
  name: OAuth 2.1
  scopes:
  - tools
  - runs:read
  type: oauth2
slug: tembrica-com-authentication
source_filename: tembrica-com-authentication.yml
source_heading: Authentication Profile
source_url: https://tembrica.com/en/register?tab=free&next=%2Fen%2Fprofile%2Fapi%3Fnew%3D1&redirect=%2Fen%2Fprofile%2Fapi%3Fnew%3D1
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tembrica.com/en/register?tab=free&next=%2Fen%2Fprofile%2Fapi%3Fnew%3D1&redirect=%2Fen%2Fprofile%2Fapi%3Fnew%3D1\nsources:\n- https://tembrica.com/en/register?tab=free&next=%2Fen%2Fprofile%2Fapi%3Fnew%3D1&redirect=%2Fen%2Fprofile%2Fapi%3Fnew%3D1\n- https://tembrica.com/auth.md\n- https://tembrica.com/v1/billing/packs\n- https://tembrica.com/docs/api/tools/transcribe\ndescription: Tembrica uses API keys and OAuth 2.1 flows for authentication.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Send `Authorization: Bearer <token or key>` to `https://tembrica.com/v1` and `https://tembrica.com/mcp`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a key via `POST https://tembrica.com/v1/start` (returns a key) or from the person’s key page.\n- type: oauth2\n  name: OAuth 2.1\n  evidence: 'The first call that needs an account answers `401` with `WWW-Authenticate`;\
  \ follow it: OAuth 2.1, authorization code with PKCE.'\n  flows:\n  - authorization_code\n  - device_code\n  scopes:\n  - tools\n  - runs:read\n  how_to_obtain: Register a client at `https://tembrica.com/oauth/register` and follow the authorization code with PKCE flow, or use the device\n    code flow as described.\nnote: Exact authorize URL is not listed on the pages; token endpoint is `https://tembrica.com/oauth/token`.\ndocs: https://tembrica.com/en/register?tab=free&next=%2Fen%2Fprofile%2Fapi%3Fnew%3D1&redirect=%2Fen%2Fprofile%2Fapi%3Fnew%3D1\n"
source_yaml_url: https://artifacts.apis.io/tembrica-com/authentication/tembrica-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Tools
- Audio
- Video
- Artificial Intelligence
---
