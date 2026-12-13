---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: bm-e-industrie-com-alerts-api-openapi.yml
  format: yaml
  label: BM Industrie Alerts API
  slug: bm-e-industrie-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-alerts-api-openapi.yml
- filename: bm-e-industrie-com-app-api-openapi.yml
  format: yaml
  label: BM Industrie App API
  slug: bm-e-industrie-com-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-app-api-openapi.yml
- filename: bm-e-industrie-com-app-sign-in-api-openapi.yml
  format: yaml
  label: BM Industrie App sign-in API
  slug: bm-e-industrie-com-app-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-app-sign-in-api-openapi.yml
- filename: bm-e-industrie-com-devices-api-openapi.yml
  format: yaml
  label: BM Industrie Devices API
  slug: bm-e-industrie-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-devices-api-openapi.yml
- filename: bm-e-industrie-com-positions-api-openapi.yml
  format: yaml
  label: BM Industrie Positions API
  slug: bm-e-industrie-com-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-positions-api-openapi.yml
- filename: bm-e-industrie-com-tracker-api-openapi.yml
  format: yaml
  label: BM Industrie Tracker API
  slug: bm-e-industrie-com-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-tracker-api-openapi.yml
- filename: bm-e-industrie-com-zones-api-openapi.yml
  format: yaml
  label: BM Industrie Zones API
  slug: bm-e-industrie-com-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bm-e-industrie-com/openapi/bm-e-industrie-com-zones-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: BM Industrie Authentication
name_suffix: Authentication
oauth_flows: []
overview: BM Industrie secures its APIs with apiKey and http across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: BM Industrie
provider_slug: bm-e-industrie-com
scheme_count: 5
schemes:
- description: 'Your API key, e.g. `bmk_live_...`. It is shown once when created and stored hashed, so it cannot be recovered afterwards — issue a new one instead. `Authorization: Bearer <key>` is accepted as an alternative for clients that cannot set custom headers.'
  in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/bm-e-industrie-com-track-openapi.yml
  type: apiKey
- description: 'A personal access token from `POST /api/v1/auth/login`, sent as `Authorization: Bearer <token>`. It identifies one user, and what it may do is the intersection of the token''s own abilities and that user''s current role — so changing someone''s role takes effect on their next request, with no need to revoke anything.'
  name: appUser
  scheme: bearer
  sources:
  - openapi/bm-e-industrie-com-track-openapi.yml
  type: http
- alternatives:
  - 'Authorization: Bearer sk_live_...'
  api: BMI Pay
  description: Every request carries an API key, in either header. Keys are shown once. Only a hash is stored, so a lost key cannot be recovered — issue a new one in the merchant portal and revoke the old. Each key belongs to one application; withdrawals can be limited to an IP allowlist.
  in: header
  key_prefixes:
  - sk_live_
  - sk_test_
  name: payApiKey
  parameter: X-API-Key
  sources:
  - https://pay.bm-e-industrie.com/docs
  type: apiKey
- alternatives:
  - api_key query parameter
  api: BMI Maps
  description: Pass it as a query parameter or HTTP header (header recommended). Keys are issued on request (Contact to request an API key) and managed in the customer portal.
  in: header
  name: mapsApiKey
  parameter: X-API-Key
  sources:
  - https://maps.bm-e-industrie.com/docs.php
  type: apiKey
- api: BMI KYC
  bearerFormat: JWT
  description: All API requests require a JWT Bearer token obtained by logging in (POST /auth/login, application/x-www-form-urlencoded username/password). Tokens expire after 8 days.
  name: kycBearer
  scheme: bearer
  sources:
  - https://kyc.bm-e-industrie.com/docs.html
  type: http
slug: bm-e-industrie-com-authentication
source_filename: bm-e-industrie-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: searched\nsource: https://tracker.bm-e-industrie.com/developers\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Your API key, e.g. `bmk_live_...`. It is shown once when created and stored hashed, so\n    it cannot be recovered afterwards — issue a new one instead. `Authorization: Bearer <key>` is accepted\n    as an alternative for clients that cannot set custom headers.'\n  sources:\n  - openapi/bm-e-industrie-com-track-openapi.yml\n- name: appUser\n  type: http\n  scheme: bearer\n  description: 'A personal access token from `POST /api/v1/auth/login`, sent as `Authorization: Bearer\n    <token>`. It identifies one user, and what it may do is the intersection of the token''s own abilities\n    and that user''s current role — so changing someone''s role takes effect on their next request, with\n    no need to revoke\
  \ anything.'\n  sources:\n  - openapi/bm-e-industrie-com-track-openapi.yml\n- name: payApiKey\n  api: BMI Pay\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  alternatives:\n  - 'Authorization: Bearer sk_live_...'\n  key_prefixes:\n  - sk_live_\n  - sk_test_\n  description: Every request carries an API key, in either header. Keys are shown once. Only a hash is\n    stored, so a lost key cannot be recovered — issue a new one in the merchant portal and revoke the\n    old. Each key belongs to one application; withdrawals can be limited to an IP allowlist.\n  sources:\n  - https://pay.bm-e-industrie.com/docs\n- name: mapsApiKey\n  api: BMI Maps\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  alternatives:\n  - api_key query parameter\n  description: Pass it as a query parameter or HTTP header (header recommended). Keys are issued on request\n    (Contact to request an API key) and managed in the customer portal.\n  sources:\n  - https://maps.bm-e-industrie.com/docs.php\n\
  - name: kycBearer\n  api: BMI KYC\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: All API requests require a JWT Bearer token obtained by logging in (POST /auth/login, application/x-www-form-urlencoded\n    username/password). Tokens expire after 8 days.\n  sources:\n  - https://kyc.bm-e-industrie.com/docs.html\ndocs: https://tracker.bm-e-industrie.com/developers\ndocs_all:\n- https://tracker.bm-e-industrie.com/developers\n- https://pay.bm-e-industrie.com/docs\n- https://maps.bm-e-industrie.com/docs.php\n- https://kyc.bm-e-industrie.com/docs.html\n"
source_yaml_url: https://artifacts.apis.io/bm-e-industrie-com/authentication/bm-e-industrie-com-authentication.yml
summary_line: apiKey/http · 5 schemes
tags:
- Company
- Payments
- Mobile Money
- Geocoding
- Maps
- Identity Verification
- KYC
- Fleet Tracking
- Africa
- Cameroon
---
