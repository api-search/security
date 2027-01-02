---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: interledger-org-grant-api-openapi.yml
  format: yaml
  label: Interledger Foundation Grant API
  slug: interledger-org-grant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interledger-org/openapi/interledger-org-grant-api-openapi.yml
- filename: interledger-org-incoming-payment-api-openapi.yml
  format: yaml
  label: Interledger Foundation Incoming Payment API
  slug: interledger-org-incoming-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interledger-org/openapi/interledger-org-incoming-payment-api-openapi.yml
- filename: interledger-org-outgoing-payment-api-openapi.yml
  format: yaml
  label: Interledger Foundation Outgoing Payment API
  slug: interledger-org-outgoing-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interledger-org/openapi/interledger-org-outgoing-payment-api-openapi.yml
- filename: interledger-org-quote-api-openapi.yml
  format: yaml
  label: Interledger Foundation Quote API
  slug: interledger-org-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interledger-org/openapi/interledger-org-quote-api-openapi.yml
- filename: interledger-org-token-api-openapi.yml
  format: yaml
  label: Interledger Foundation Token API
  slug: interledger-org-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interledger-org/openapi/interledger-org-token-api-openapi.yml
- filename: interledger-org-wallet-address-api-openapi.yml
  format: yaml
  label: Interledger Foundation Wallet Address API
  slug: interledger-org-wallet-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interledger-org/openapi/interledger-org-wallet-address-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Interledger Foundation Authentication
name_suffix: Authentication
oauth_flows: []
overview: Interledger Foundation secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Interledger Foundation
provider_slug: interledger-org
scheme_count: 1
schemes:
- description: Open Payments leverages the Grant Negotiation and Authorization Protocol (GNAP) as the mechanism by which a client instance is delegated authorization. An access token must be acquired from an authorization server and provided in the Authorization header with the prefix `GNAP`. All requests must also be signed using a client key over select headers and a digest of the request body (Signature and Signature-Input headers).
  in: header
  name: GNAP
  parameter: Authorization
  prefix: GNAP
  sources:
  - openapi/interledger-org-open-payments-auth-server-openapi.yml
  - openapi/interledger-org-open-payments-resource-server-openapi.yml
  type: apiKey
slug: interledger-org-authentication
source_filename: interledger-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://openpayments.dev/concepts/auth/\ndocs: https://openpayments.dev/concepts/auth/\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  protocol: GNAP (RFC 9635) grant negotiation plus HTTP message signatures (Ed25519)\nschemes:\n- name: GNAP\n  type: apiKey\n  in: header\n  parameter: Authorization\n  prefix: GNAP\n  description: Open Payments leverages the Grant Negotiation and Authorization Protocol\n    (GNAP) as the mechanism by which a client instance is delegated authorization.\n    An access token must be acquired from an authorization server and provided in\n    the Authorization header with the prefix `GNAP`. All requests must also be signed\n    using a client key over select headers and a digest of the request body (Signature\n    and Signature-Input headers).\n  sources:\n  - openapi/interledger-org-open-payments-auth-server-openapi.yml\n  - openapi/interledger-org-open-payments-resource-server-openapi.yml\n\
  request_signing:\n  standard: HTTP message signatures profile defined by GNAP\n  algorithm: Ed25519\n  headers:\n  - Signature\n  - Signature-Input\n  key_discovery: client public keys published at the wallet address /jwks.json (get-wallet-address-keys)\n  docs: https://openpayments.dev/identity/http-signatures/\ngrant_types:\n- name: incoming-payment\n  interactive: false (non-interactive by default; list-all action may require interaction)\n- name: quote\n  interactive: false (non-interactive by default)\n- name: outgoing-payment\n  interactive: true (Open Payments requires outgoing payment grant requests to be\n    interactive)\ntoken_lifecycle:\n  rotate: post-token\n  revoke: delete-token\n  cancel_grant: delete-continue\nnote: Grants are GNAP grants, not OAuth 2.0 grants; there are no OAuth scopes. Access\n  rights are expressed as GNAP access types and actions.\ndocs_pages:\n- https://openpayments.dev/identity/grants/\n- https://openpayments.dev/identity/http-signatures/\n- https://openpayments.dev/implement/security/\n"
source_yaml_url: https://artifacts.apis.io/interledger-org/authentication/interledger-org-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Payments
- Interledger
- Open Payments
- Open Source
- Non-Profit
- Interoperability
- Web Monetization
---
