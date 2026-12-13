---
anonymous_access: false
api_key_in: []
api_specs:
- filename: secuveri-com-age-api-openapi.yml
  format: yaml
  label: secuveri Age API
  slug: secuveri-com-age-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-age-api-openapi.yml
- filename: secuveri-com-aml-api-openapi.yml
  format: yaml
  label: secuveri Aml API
  slug: secuveri-com-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-aml-api-openapi.yml
- filename: secuveri-com-audit-log-api-openapi.yml
  format: yaml
  label: secuveri Audit Log API
  slug: secuveri-com-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-audit-log-api-openapi.yml
- filename: secuveri-com-content-credentials-api-openapi.yml
  format: yaml
  label: secuveri Content Credentials API
  slug: secuveri-com-content-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-content-credentials-api-openapi.yml
- filename: secuveri-com-documents-api-openapi.yml
  format: yaml
  label: secuveri Documents API
  slug: secuveri-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-documents-api-openapi.yml
- filename: secuveri-com-email-api-openapi.yml
  format: yaml
  label: secuveri Email API
  slug: secuveri-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-email-api-openapi.yml
- filename: secuveri-com-face-api-openapi.yml
  format: yaml
  label: secuveri Face API
  slug: secuveri-com-face-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-face-api-openapi.yml
- filename: secuveri-com-face-check-api-openapi.yml
  format: yaml
  label: secuveri Face Check API
  slug: secuveri-com-face-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-face-check-api-openapi.yml
- filename: secuveri-com-kyb-api-openapi.yml
  format: yaml
  label: secuveri Kyb API
  slug: secuveri-com-kyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-kyb-api-openapi.yml
- filename: secuveri-com-lists-api-openapi.yml
  format: yaml
  label: secuveri Lists API
  slug: secuveri-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-lists-api-openapi.yml
- filename: secuveri-com-liveness-api-openapi.yml
  format: yaml
  label: secuveri Liveness API
  slug: secuveri-com-liveness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-liveness-api-openapi.yml
- filename: secuveri-com-proof-of-address-api-openapi.yml
  format: yaml
  label: secuveri Proof Of Address API
  slug: secuveri-com-proof-of-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-proof-of-address-api-openapi.yml
- filename: secuveri-com-sessions-api-openapi.yml
  format: yaml
  label: secuveri Sessions API
  slug: secuveri-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-sessions-api-openapi.yml
- filename: secuveri-com-verifications-api-openapi.yml
  format: yaml
  label: secuveri Verifications API
  slug: secuveri-com-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-verifications-api-openapi.yml
- filename: secuveri-com-wallet-requests-api-openapi.yml
  format: yaml
  label: secuveri Wallet Requests API
  slug: secuveri-com-wallet-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-wallet-requests-api-openapi.yml
- filename: secuveri-com-webhooks-api-openapi.yml
  format: yaml
  label: secuveri Webhooks API
  slug: secuveri-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-webhooks-api-openapi.yml
- filename: secuveri-com-well-known-api-openapi.yml
  format: yaml
  label: secuveri .well Known API
  slug: secuveri-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-well-known-api-openapi.yml
- filename: secuveri-com-workflows-api-openapi.yml
  format: yaml
  label: secuveri Workflows API
  slug: secuveri-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secuveri-com/openapi/secuveri-com-workflows-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: secuveri Authentication
name_suffix: Authentication
oauth_flows: []
overview: secuveri declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: secuveri
provider_slug: secuveri-com
scheme_count: 1
schemes:
- evidence: Sessions POST https://api-verify.secuveri.com/v1/sessions with your API key in x-api-key .
  header: x-api-key
  location: header
  name: API Key
  type: apiKey
slug: secuveri-com-authentication
source_filename: secuveri-com-authentication.yml
source_heading: Authentication Profile
source_url: https://app.secuveri.com/docs/reauth.md
source_yaml: "generated: '2026-12-08'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://app.secuveri.com/docs/reauth.md\nsources:\n- https://app.secuveri.com/docs/reauth.md\n- https://app.secuveri.com/docs/reauth\n- https://app.secuveri.com/docs/sessions\n- https://app.secuveri.com/docs/content-credentials.md\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Sessions POST https://api-verify.secuveri.com/v1/sessions with your API key in x-api-key .\n  location: header\n  header: x-api-key\ndocs: https://app.secuveri.com/docs/reauth.md\n"
source_yaml_url: https://artifacts.apis.io/secuveri-com/authentication/secuveri-com-authentication.yml
summary_line: 1 scheme
tags:
- Identity Verification
- Age Verification
- KYC
- Compliance
- White Label
- On-Premises
- NFC verification
---
