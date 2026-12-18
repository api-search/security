---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Farel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Farel declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Farel
provider_slug: farel
scheme_count: 4
schemes:
- api: farel:agency-api
  description: API key generated in the agency web portal under Settings - API-key. An X-Airline-ID header is required when the key is connected to more than one airline, and recommended on every request.
  docs: https://docs.farel.io/agency-api.html
  header: X-AGENCY-API-KEY
  in: header
  name: AgencyApiKey
  type: apiKey
- api: farel:kiosk-api
  description: Bearer token of an airline user with the DCS Operator role, obtained from POST /v1/auth/login (phone + password, User-Area ADMIN header) and returned in the Authorization response header. A token is valid for 30 days; log in again on 401. X-AIRLINE-ID header required on every request.
  docs: https://docs.farel.io/kiosk-api.html
  name: KioskBearer
  scheme: bearer
  token_lifetime: 30 days
  type: http
- api: farel:distribution-api
  bearerFormat: JWT
  description: Two phases. POST /distribution/v1/sessions (the only unauthenticated endpoint) is signed with the partner's pre-shared secret as lowercase hex HMAC-SHA256 over partner_id, timestamp, nonce and body hash, sent in X-Partner-Id, X-Timestamp, X-Nonce and X-Signature headers; it returns a short-lived, scope-limited Bearer token (JWT) carrying partner identity, settlement currency, locale and granted scopes. Every other endpoint is called with Authorization Bearer.
  docs: https://docs.farel.io/distribution-api.html#_authentication
  name: DistributionSession
  scheme: bearer
  scopes_ref: scopes/farel-scopes.yml
  signing:
    algorithm: HMAC-SHA256
    headers:
    - X-Partner-Id
    - X-Timestamp
    - X-Nonce
    - X-Signature
    nonce_single_use: true
  type: http
- api: farel:distribution-api
  description: Operator endpoints under /v1/admin/distribution/... use airline-operator authentication carrying the DISTRIBUTION_MANAGEMENT role; they are called by airline operators via the Farel admin console, not by partners.
  docs: https://docs.farel.io/distribution-api.html#_operator_endpoints
  name: DistributionOperator
  type: other
slug: farel-authentication
source_filename: farel-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.farel.io/distribution-api.html#_authentication\nname: Farel authentication\nnote: No OpenAPI is published (the Distribution API schema distribution-v1.yaml is available on request only), so this profile is read from the three docs pages. Each API is hosted on the operating airline's own domain and every API also takes an airline-identifying header.\nschemes:\n- name: AgencyApiKey\n  api: farel:agency-api\n  type: apiKey\n  in: header\n  header: X-AGENCY-API-KEY\n  description: API key generated in the agency web portal under Settings - API-key. An X-Airline-ID header is required when the key is connected to more than one airline, and recommended on every request.\n  docs: https://docs.farel.io/agency-api.html\n- name: KioskBearer\n  api: farel:kiosk-api\n  type: http\n  scheme: bearer\n  description: Bearer token of an airline user with the DCS Operator role, obtained from POST /v1/auth/login (phone + password,\
  \ User-Area ADMIN header) and returned in the Authorization response header. A token is valid for 30 days; log in again on 401. X-AIRLINE-ID header required on every request.\n  token_lifetime: 30 days\n  docs: https://docs.farel.io/kiosk-api.html\n- name: DistributionSession\n  api: farel:distribution-api\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Two phases. POST /distribution/v1/sessions (the only unauthenticated endpoint) is signed with the partner's pre-shared secret as lowercase hex HMAC-SHA256 over partner_id, timestamp, nonce and body hash, sent in X-Partner-Id, X-Timestamp, X-Nonce and X-Signature headers; it returns a short-lived, scope-limited Bearer token (JWT) carrying partner identity, settlement currency, locale and granted scopes. Every other endpoint is called with Authorization Bearer.\n  signing:\n    algorithm: HMAC-SHA256\n    headers: [X-Partner-Id, X-Timestamp, X-Nonce, X-Signature]\n    nonce_single_use: true\n  scopes_ref: scopes/farel-scopes.yml\n\
  \  docs: https://docs.farel.io/distribution-api.html#_authentication\n- name: DistributionOperator\n  api: farel:distribution-api\n  type: other\n  description: Operator endpoints under /v1/admin/distribution/... use airline-operator authentication carrying the DISTRIBUTION_MANAGEMENT role; they are called by airline operators via the Farel admin console, not by partners.\n  docs: https://docs.farel.io/distribution-api.html#_operator_endpoints\n"
source_yaml_url: https://artifacts.apis.io/farel/authentication/farel-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Airlines
- Aviation
- Passenger Service System
- Reservations
- Travel
- Check-In
- Distribution
- Payments
---
