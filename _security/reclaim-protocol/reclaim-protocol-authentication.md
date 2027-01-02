---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: reclaim-protocol-agents-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Agents API
  slug: reclaim-protocol-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-agents-api-openapi.yml
- filename: reclaim-protocol-billing-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Billing API
  slug: reclaim-protocol-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-billing-api-openapi.yml
- filename: reclaim-protocol-callbacks-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Callbacks API
  slug: reclaim-protocol-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-callbacks-api-openapi.yml
- filename: reclaim-protocol-contributions-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Contributions API
  slug: reclaim-protocol-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-contributions-api-openapi.yml
- filename: reclaim-protocol-discovery-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Discovery API
  slug: reclaim-protocol-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-discovery-api-openapi.yml
- filename: reclaim-protocol-mcp-api-openapi.yml
  format: yaml
  label: Reclaim Protocol MCP API
  slug: reclaim-protocol-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-mcp-api-openapi.yml
- filename: reclaim-protocol-meta-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Meta API
  slug: reclaim-protocol-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-meta-api-openapi.yml
- filename: reclaim-protocol-organizations-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Organizations API
  slug: reclaim-protocol-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-organizations-api-openapi.yml
- filename: reclaim-protocol-providers-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Providers API
  slug: reclaim-protocol-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-providers-api-openapi.yml
- filename: reclaim-protocol-verification-clients-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Verification Clients API
  slug: reclaim-protocol-verification-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-verification-clients-api-openapi.yml
- filename: reclaim-protocol-zkfetch-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Zk Fetch API
  slug: reclaim-protocol-zkfetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-zkfetch-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: derived
name: Reclaim Protocol Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reclaim Protocol secures its APIs with apiKey and http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Reclaim Protocol
provider_slug: reclaim-protocol
scheme_count: 4
schemes:
- description: Opaque session token issued by the email OTP flow (`POST /auth/otp` then `POST /auth/otp/verify`). Sent as a bearer header or the `rp_session` cookie; the server resolves it to a `User`. `POST /logout` revokes it.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/reclaim-protocol-openapi.yml
  type: http
- description: 'Public UUID of the registered Verification Client. On session endpoints it must match the session''s immutable verificationClientId; on `/client/*` it names the calling client. On its own it does not authenticate: `/client/*` always also needs VerificationClientKey, and session endpoints need it once the client holds a key. Client-reported metadata remains untrusted, and Consumers must verify every'
  in: header
  name: VerificationClientId
  parameter: x-reclaim-vc-id
  sources:
  - openapi/reclaim-protocol-openapi.yml
  type: apiKey
- bearerFormat: rorg_token
  description: Per-organization API key (`rorg_…`), issued by `POST /orgs/{orgId}/token`. An org may hold several keys (issue new / revoke old independently). The server stores only an HMAC of each key and resolves a presented key to its organization. This is the runtime auth for all programmatic verification operations — creating callback subscriptions, the org's encryption credential, and verification sessions, plus reading session state. Treat it like a password.
  name: OrgToken
  scheme: bearer
  sources:
  - openapi/reclaim-protocol-openapi.yml
  type: http
- bearerFormat: rvc_key
  description: 'API key issued to a verification client (`rvc_…`), sent as `Authorization: Bearer` with `x-reclaim-vc-id`. Always required on `/client/*`, so a client with no keys can''t call it. On session endpoints it is required once the client has any key; a client with no keys sends only `x-reclaim-vc-id` there.'
  name: VerificationClientKey
  scheme: bearer
  sources:
  - openapi/reclaim-protocol-openapi.yml
  type: http
slug: reclaim-protocol-authentication
source_filename: reclaim-protocol-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/reclaim-protocol-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Opaque session token issued by the email OTP flow (`POST /auth/otp` then `POST /auth/otp/verify`).\n    Sent as a bearer header or the `rp_session` cookie; the server resolves it to a `User`. `POST /logout` revokes\n    it.\n  sources:\n  - openapi/reclaim-protocol-openapi.yml\n- name: VerificationClientId\n  type: apiKey\n  in: header\n  parameter: x-reclaim-vc-id\n  description: 'Public UUID of the registered Verification Client. On session endpoints it must match the session''s\n    immutable verificationClientId; on `/client/*` it names the calling client. On its own it does not authenticate:\n    `/client/*` always also needs VerificationClientKey, and session endpoints need it once the client holds a key.\n    Client-reported metadata remains\
  \ untrusted, and Consumers must verify every'\n  sources:\n  - openapi/reclaim-protocol-openapi.yml\n- name: OrgToken\n  type: http\n  scheme: bearer\n  bearerFormat: rorg_token\n  description: \"Per-organization API key (`rorg_\\u2026`), issued by `POST /orgs/{orgId}/token`. An org may hold\\\n    \\ several keys (issue new / revoke old independently). The server stores only an HMAC of each key and resolves\\\n    \\ a presented key to its organization. This is the runtime auth for all programmatic verification operations\\\n    \\ \\u2014 creating callback subscriptions, the org's encryption credential, and verification sessions, plus reading\\\n    \\ session state. Treat it like a password.\"\n  sources:\n  - openapi/reclaim-protocol-openapi.yml\n- name: VerificationClientKey\n  type: http\n  scheme: bearer\n  bearerFormat: rvc_key\n  description: \"API key issued to a verification client (`rvc_\\u2026`), sent as `Authorization: Bearer` with `x-reclaim-vc-id`.\\\n    \\ Always required\
  \ on `/client/*`, so a client with no keys can't call it. On session endpoints it is required\\\n    \\ once the client has any key; a client with no keys sends only `x-reclaim-vc-id` there.\"\n  sources:\n  - openapi/reclaim-protocol-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/reclaim-protocol/authentication/reclaim-protocol-authentication.yml
summary_line: apiKey/http · 4 schemes
tags:
- Company
- Identity Verification
- Zero-Knowledge Proofs
- zkTLS
- Data Verification
- Privacy
- Web3
- Attestation
---
