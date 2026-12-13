---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: publicaml-org-attestation-api-openapi.yml
  format: yaml
  label: PublicAML Attestation API
  slug: publicaml-org-attestation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-attestation-api-openapi.yml
- filename: publicaml-org-entities-api-openapi.yml
  format: yaml
  label: PublicAML Entities API
  slug: publicaml-org-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-entities-api-openapi.yml
- filename: publicaml-org-graph-api-openapi.yml
  format: yaml
  label: PublicAML Graph API
  slug: publicaml-org-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-graph-api-openapi.yml
- filename: publicaml-org-incidents-api-openapi.yml
  format: yaml
  label: PublicAML Incidents API
  slug: publicaml-org-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-incidents-api-openapi.yml
- filename: publicaml-org-reference-api-openapi.yml
  format: yaml
  label: PublicAML Reference API
  slug: publicaml-org-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-reference-api-openapi.yml
- filename: publicaml-org-screening-api-openapi.yml
  format: yaml
  label: PublicAML Screening API
  slug: publicaml-org-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-screening-api-openapi.yml
- filename: publicaml-org-service-api-openapi.yml
  format: yaml
  label: PublicAML Service API
  slug: publicaml-org-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-service-api-openapi.yml
- filename: publicaml-org-tracing-api-openapi.yml
  format: yaml
  label: PublicAML Tracing API
  slug: publicaml-org-tracing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-tracing-api-openapi.yml
- filename: publicaml-org-webhooks-api-openapi.yml
  format: yaml
  label: PublicAML Webhooks API
  slug: publicaml-org-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-webhooks-api-openapi.yml
- filename: publicaml-org-write-api-openapi.yml
  format: yaml
  label: PublicAML Write API
  slug: publicaml-org-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicaml-org/openapi/publicaml-org-write-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: PublicAML Authentication
name_suffix: Authentication
oauth_flows: []
overview: PublicAML secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PublicAML
provider_slug: publicaml-org
scheme_count: 3
schemes:
- description: Public key identifier (`pk_…`). On reads it removes the rate limit and unlocks your own pushed labels. It CANNOT write. A key that is unknown, revoked or expired is refused with `401 invalid_api_key` rather than silently ignored.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/publicaml-org-openapi.json
  type: apiKey
- description: Unix milliseconds. Must be within 5 minutes of server time.
  in: header
  name: HmacTimestamp
  parameter: X-Timestamp
  sources:
  - openapi/publicaml-org-openapi.json
  type: apiKey
- description: Hex HMAC-SHA256 over `{timestamp}\n{METHOD}\n{path}\n{body}` keyed with your secret, where `{path}` is the request path and, ONLY when the URL has a query string, `?` plus the query exactly as sent (`/v1/webhooks/events?endpoint_id=we_1&limit=50`); without a query there is no `?` (`/v1/webhooks/endpoints`, not `/v1/webhooks/endpoints?` — that fails with `invalid_signature`). `{body}` is the raw bo
  in: header
  name: HmacSignature
  parameter: X-Signature
  sources:
  - openapi/publicaml-org-openapi.json
  type: apiKey
slug: publicaml-org-authentication
source_filename: publicaml-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/publicaml-org-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Public key identifier (`pk_…`). On reads it removes the rate limit and unlocks\n    your own pushed labels. It CANNOT write. A key that is unknown, revoked or expired is refused\n    with `401 invalid_api_key` rather than silently ignored.\n  sources:\n  - openapi/publicaml-org-openapi.json\n- name: HmacTimestamp\n  type: apiKey\n  in: header\n  parameter: X-Timestamp\n  description: Unix milliseconds. Must be within 5 minutes of server time.\n  sources:\n  - openapi/publicaml-org-openapi.json\n- name: HmacSignature\n  type: apiKey\n  in: header\n  parameter: X-Signature\n  description: Hex HMAC-SHA256 over `{timestamp}\\n{METHOD}\\n{path}\\n{body}` keyed with your\n    secret, where `{path}` is the request path and, ONLY when the URL\
  \ has a query string, `?`\n    plus the query exactly as sent (`/v1/webhooks/events?endpoint_id=we_1&limit=50`); without\n    a query there is no `?` (`/v1/webhooks/endpoints`, not `/v1/webhooks/endpoints?` — that\n    fails with `invalid_signature`). `{body}` is the raw bo\n  sources:\n  - openapi/publicaml-org-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/publicaml-org/authentication/publicaml-org-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Cryptocurrency
- AML
- Transaction Monitoring
- Non-Profit
- Screening
---
