---
anonymous_access: false
api_key_in: []
api_specs:
- filename: versa-openapi-generated.yml
  format: yaml
  label: Versa Platform API
  slug: versa-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/versa/openapi/_ae-authored/versa-openapi-generated.yml
- filename: versa-openapi-generated.yml
  format: yaml
  label: Versa Registry API
  slug: versa-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/versa/openapi/_ae-authored/versa-openapi-generated.yml
- filename: versa-openapi-generated.yml
  format: yaml
  label: Versa Custodial API
  slug: versa-custodial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/versa/openapi/_ae-authored/versa-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Versa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Versa declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Versa
provider_slug: versa
scheme_count: 3
schemes:
- applies_to:
  - api.versa.org
  - registry.versa.org
  - custodial.versa.org
  credentials: Client ID and client secret issued per client in the Versa app (production and test credentials).
  description: 'Every request carries your client credentials in an Authorization header using the Basic scheme, either as the raw pair or base64-encoded: Authorization: Basic CLIENT_ID:CLIENT_SECRET.'
  name: clientCredentialsBasic
  scheme: basic
  source: https://docs.versa.org/transactions_api
  type: http
- algorithm: HMAC-SHA1, base64 encoded
  description: Use your webhook secret to produce an HMAC verification token from the request body and compare it to the X-Request-Signature header; secrets can be rotated with PUT /webhook/:id/rotate.
  direction: inbound (verifying deliveries)
  header: X-Request-Signature
  name: webhookSignature
  source: https://docs.versa.org/receiving
  type: hmac
- description: Versa Link is initialized with a link token generated server-side with POST https://registry.versa.org/link_token using client credentials.
  name: linkToken
  source: https://docs.versa.org/link
  type: token
slug: versa-authentication
source_filename: versa-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.versa.org/transactions_api\ndocs: https://docs.versa.org/transactions_api\nsummary: Versa client APIs (Events, Transactions, Files, Flags, webhook management, registry) authenticate with organization client credentials over HTTP Basic. Production and test client credentials exist; test credentials answer from fixed examples. Inbound webhook deliveries are verified with an HMAC-SHA1 signature in X-Request-Signature computed with the webhook secret. Versa Link uses a short-lived link token generated server-side.\nschemes:\n- name: clientCredentialsBasic\n  type: http\n  scheme: basic\n  description: 'Every request carries your client credentials in an Authorization header using the Basic scheme, either as the raw pair or base64-encoded: Authorization: Basic CLIENT_ID:CLIENT_SECRET.'\n  credentials: Client ID and client secret issued per client in the Versa app (production and test credentials).\n  applies_to:\n \
  \ - api.versa.org\n  - registry.versa.org\n  - custodial.versa.org\n  source: https://docs.versa.org/transactions_api\n- name: webhookSignature\n  type: hmac\n  header: X-Request-Signature\n  algorithm: HMAC-SHA1, base64 encoded\n  description: Use your webhook secret to produce an HMAC verification token from the request body and compare it to the X-Request-Signature header; secrets can be rotated with PUT /webhook/:id/rotate.\n  direction: inbound (verifying deliveries)\n  source: https://docs.versa.org/receiving\n- name: linkToken\n  type: token\n  description: Versa Link is initialized with a link token generated server-side with POST https://registry.versa.org/link_token using client credentials.\n  source: https://docs.versa.org/link\ndocs_pages:\n- https://docs.versa.org/transactions_api\n- https://docs.versa.org/events_api\n- https://docs.versa.org/webhooks\n- https://docs.versa.org/receiving\n- https://docs.versa.org/link\n"
source_yaml_url: https://artifacts.apis.io/versa/authentication/versa-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Receipts
- Expense Management
- Travel
- Hotel Folios
- Invoices
- Fintech
- Webhook
---
