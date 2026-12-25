---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: fpjs-io-api-keys-api-openapi.yml
  format: yaml
  label: Fingerprint API Keys API
  slug: fpjs-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-api-keys-api-openapi.yml
- filename: fpjs-io-edge-api-openapi.yml
  format: yaml
  label: Fingerprint Edge API
  slug: fpjs-io-edge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-edge-api-openapi.yml
- filename: fpjs-io-encryption-keys-api-openapi.yml
  format: yaml
  label: Fingerprint Encryption Keys API
  slug: fpjs-io-encryption-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-encryption-keys-api-openapi.yml
- filename: fpjs-io-environments-api-openapi.yml
  format: yaml
  label: Fingerprint Environments API
  slug: fpjs-io-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-environments-api-openapi.yml
- filename: fpjs-io-events-api-openapi.yml
  format: yaml
  label: Fingerprint Events API
  slug: fpjs-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-events-api-openapi.yml
- filename: fpjs-io-filtering-rules-api-openapi.yml
  format: yaml
  label: Fingerprint Filtering Rules API
  slug: fpjs-io-filtering-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-filtering-rules-api-openapi.yml
- filename: fpjs-io-fingerprint-api-openapi.yml
  format: yaml
  label: Fingerprint Fingerprint API
  slug: fpjs-io-fingerprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-fingerprint-api-openapi.yml
- filename: fpjs-io-health-api-openapi.yml
  format: yaml
  label: Fingerprint Health API
  slug: fpjs-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-health-api-openapi.yml
- filename: fpjs-io-labels-api-openapi.yml
  format: yaml
  label: Fingerprint Labels API
  slug: fpjs-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-labels-api-openapi.yml
- filename: fpjs-io-marketplace-vercel-api-openapi.yml
  format: yaml
  label: Fingerprint Marketplace Vercel API
  slug: fpjs-io-marketplace-vercel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-marketplace-vercel-api-openapi.yml
- filename: fpjs-io-subdomains-api-openapi.yml
  format: yaml
  label: Fingerprint Subdomains API
  slug: fpjs-io-subdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-subdomains-api-openapi.yml
- filename: fpjs-io-visitors-api-openapi.yml
  format: yaml
  label: Fingerprint Visitors API
  slug: fpjs-io-visitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-visitors-api-openapi.yml
- filename: fpjs-io-webhook-rules-api-openapi.yml
  format: yaml
  label: Fingerprint Webhook Rules API
  slug: fpjs-io-webhook-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-webhook-rules-api-openapi.yml
- filename: fpjs-io-webhooks-api-openapi.yml
  format: yaml
  label: Fingerprint Webhooks API
  slug: fpjs-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fpjs-io/openapi/fpjs-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Fingerprint Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fingerprint secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Fingerprint
provider_slug: fpjs-io
scheme_count: 3
schemes:
- bearerFormat: JWT
  docs_quote: 'When making an API request, add the `Authorization: Bearer SECRET_API_KEY` HTTP header with your secret API key.'
  name: Management-API-key
  notes: 'The same Authorization Bearer scheme is used by Server API v4 (secret API key) and the Management API (Management API key). Server API docs: "All unauthenticated requests will return a `HTTP 403 Forbidden` response." Management API docs: "Requests without a valid Authorization header will return `HTTP 401` error." Management API also requires an X-API-Version header (latest 2025-11-20).'
  scheme: bearer
  sources:
  - openapi/fpjs-io-management-api-openapi.yml
  - openapi/fpjs-io-server-api-openapi.yml
  type: http
  unauthenticated_status:
    management_api: 401
    server_api_v4: 403
- in: header
  name: ApiKeyHeader
  notes: Server API v3 only (deprecated major version; see lifecycle).
  parameter: Auth-API-Key
  sources:
  - openapi/fpjs-io-server-api-v3-openapi.yml
  type: apiKey
- in: query
  name: ApiKeyQuery
  notes: Server API v3 only.
  parameter: api_key
  sources:
  - openapi/fpjs-io-server-api-v3-openapi.yml
  type: apiKey
slug: fpjs-io-authentication
source_filename: fpjs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.fingerprint.com/reference/server-api.md\n- https://docs.fingerprint.com/reference/management-api-authentication.md\n- openapi/fpjs-io-management-api-openapi.yml\n- openapi/fpjs-io-server-api-openapi.yml\n- openapi/fpjs-io-server-api-v3-openapi.yml\ndocs: https://docs.fingerprint.com/reference/management-api-authentication.md\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\n  key_types:\n  - name: Public API key\n    use: Client-side identification requests (JavaScript agent, mobile SDKs); billable Identification API calls.\n  - name: Secret API key\n    use: Server API (api.fpjs.io, eu.api.fpjs.io, ap.api.fpjs.io); \"Optionally they can be workspace-scoped.\"\n  - name: Management API key\n    use: Management API (management-api.fpjs.io); created on the Management API tab of the dashboard API Keys page.\n  - name: Proxy key\n    use: Authenticates proxy integrations.\nschemes:\n\
  - name: Management-API-key\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  docs_quote: \"When making an API request, add the `Authorization: Bearer SECRET_API_KEY` HTTP header with your secret API key.\"\n  unauthenticated_status:\n    server_api_v4: 403\n    management_api: 401\n  notes: >-\n    The same Authorization Bearer scheme is used by Server API v4 (secret API key) and the\n    Management API (Management API key). Server API docs: \"All unauthenticated requests will\n    return a `HTTP 403 Forbidden` response.\" Management API docs: \"Requests without a valid\n    Authorization header will return `HTTP 401` error.\" Management API also requires an\n    X-API-Version header (latest 2025-11-20).\n  sources:\n  - openapi/fpjs-io-management-api-openapi.yml\n  - openapi/fpjs-io-server-api-openapi.yml\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: Auth-API-Key\n  notes: Server API v3 only (deprecated major version; see lifecycle).\n  sources:\n  - openapi/fpjs-io-server-api-v3-openapi.yml\n\
  - name: ApiKeyQuery\n  type: apiKey\n  in: query\n  parameter: api_key\n  notes: Server API v3 only.\n  sources:\n  - openapi/fpjs-io-server-api-v3-openapi.yml\ncli_auth:\n  description: >-\n    The Fingerprint CLI signs in with OAuth 2.0 Authorization Code with PKCE through the browser\n    and stores a workspace-scoped API key at ~/.config/fingerprint/auth.json.\n  source: https://raw.githubusercontent.com/fingerprintjs/fingerprint-cli/main/README.md\n"
source_yaml_url: https://artifacts.apis.io/fpjs-io/authentication/fpjs-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Device Intelligence
- Fraud Prevention
- Browser Fingerprinting
- Bot Detection
- Identity
- Security
- Mobile SDK
---
