---
anonymous_access: false
api_key_in: []
api_specs:
- filename: token-transit-openapi-generated.yml
  format: yaml
  label: Token Transit API
  slug: token-transit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/token-transit/openapi/_ae-authored/token-transit-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Token Transit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Token Transit declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Token Transit
provider_slug: token-transit
scheme_count: 3
schemes:
- environments:
  - infix: _fake_
    name: fake
  - infix: _test_
    name: test
  - infix: _live_
    name: live
  header: Token-Transit-Api-Key
  in: header
  issuance: Keys are sent during the integration process; they cannot be re-sent, and a lost or compromised key is replaced and the old one invalidated.
  key_types:
  - access: Agency information
    prefix: pk
    type: publishable
    usage: App or web clients
  - access: All
    prefix: sk
    type: secret
    usage: Backend servers only
  name: ApiKey
  type: apiKey
- algorithms:
  - RS256
  - RS384
  - RS512
  - ES256
  - ES384
  - ES512
  bearerFormat: JWT
  claims_optional:
  - aud (tokentransit.com)
  - iss
  - jti
  - phone_number
  - device_id (conditionally required for visual tickets)
  claims_required:
  - iat
  - exp
  - sub
  - email
  header: Authorization
  name: UserJWT
  scheme: bearer
  type: http
  verification: Token Transit fetches the partner's publicly accessible JWKS (RFC 7517) over HTTPS from a URL the partner provides; JWTs should be short-lived (under 10 minutes).
- cookie: user_session_id
  in: cookie
  name: UserSession
  note: Set on any successful request sent with a JWT (except /user/logout); may expire at any time, so fall back to a JWT on 401. Destroyed with POST /user/logout.
  type: apiKey
slug: token-transit-authentication
source_filename: token-transit-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://tokentransit.com/developer/docs/api/ticketing.html#api-authentication\ndocs: https://tokentransit.com/developer/docs/api/ticketing.html#api-authentication\nsummary: 'Service authentication uses an API key in the Token-Transit-Api-Key header (publishable pk / secret sk keys, with _fake_, _test_ and _live_ environment infixes), issued during the integration process and signed against a partner-supplied public RSA key. User endpoints additionally require a partner-signed JWT (RS256/384/512 or ES256/384/512) sent as Authorization: Bearer, verified against the partner''s JWKS URL, or a user_session_id cookie returned after a successful JWT call. All calls must be made over HTTPS.'\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  header: Token-Transit-Api-Key\n  key_types:\n  - type: publishable\n    prefix: pk\n    access: Agency information\n    usage: App or web clients\n  - type: secret\n    prefix: sk\n   \
  \ access: All\n    usage: Backend servers only\n  environments:\n  - name: fake\n    infix: _fake_\n  - name: test\n    infix: _test_\n  - name: live\n    infix: _live_\n  issuance: Keys are sent during the integration process; they cannot be re-sent, and a lost or compromised key is replaced and the old one invalidated.\n- name: UserJWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  header: Authorization\n  algorithms:\n  - RS256\n  - RS384\n  - RS512\n  - ES256\n  - ES384\n  - ES512\n  claims_required:\n  - iat\n  - exp\n  - sub\n  - email\n  claims_optional:\n  - aud (tokentransit.com)\n  - iss\n  - jti\n  - phone_number\n  - device_id (conditionally required for visual tickets)\n  verification: Token Transit fetches the partner's publicly accessible JWKS (RFC 7517) over HTTPS from a URL the partner provides; JWTs should be short-lived (under 10 minutes).\n- name: UserSession\n  type: apiKey\n  in: cookie\n  cookie: user_session_id\n  note: Set on any successful request sent\
  \ with a JWT (except /user/logout); may expire at any time, so fall back to a JWT on 401. Destroyed with POST /user/logout.\n"
source_yaml_url: https://artifacts.apis.io/token-transit/authentication/token-transit-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Transit
- Transportation
- Mobile Ticketing
- Fare Collection
- Payments
- Public Transportation
---
