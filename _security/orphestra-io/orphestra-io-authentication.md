---
anonymous_access: false
api_key_in: []
api_specs:
- filename: orphestra-io-audio-api-openapi.yml
  format: yaml
  label: Orphestra Audio API
  slug: orphestra-io-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-audio-api-openapi.yml
- filename: orphestra-io-deals-api-openapi.yml
  format: yaml
  label: Orphestra Deals API
  slug: orphestra-io-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-deals-api-openapi.yml
- filename: orphestra-io-deliveries-api-openapi.yml
  format: yaml
  label: Orphestra Deliveries API
  slug: orphestra-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-deliveries-api-openapi.yml
- filename: orphestra-io-detect-api-openapi.yml
  format: yaml
  label: Orphestra Detect API
  slug: orphestra-io-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-detect-api-openapi.yml
- filename: orphestra-io-embed-api-openapi.yml
  format: yaml
  label: Orphestra Embed API
  slug: orphestra-io-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-embed-api-openapi.yml
- filename: orphestra-io-envelopes-api-openapi.yml
  format: yaml
  label: Orphestra Envelopes API
  slug: orphestra-io-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-envelopes-api-openapi.yml
- filename: orphestra-io-intakes-api-openapi.yml
  format: yaml
  label: Orphestra Intakes API
  slug: orphestra-io-intakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-intakes-api-openapi.yml
- filename: orphestra-io-integrations-api-openapi.yml
  format: yaml
  label: Orphestra Integrations API
  slug: orphestra-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-integrations-api-openapi.yml
- filename: orphestra-io-keys-api-openapi.yml
  format: yaml
  label: Orphestra Keys API
  slug: orphestra-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-keys-api-openapi.yml
- filename: orphestra-io-mcp-api-openapi.yml
  format: yaml
  label: Orphestra MCP API
  slug: orphestra-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-mcp-api-openapi.yml
- filename: orphestra-io-oembed-api-openapi.yml
  format: yaml
  label: Orphestra Oembed API
  slug: orphestra-io-oembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-oembed-api-openapi.yml
- filename: orphestra-io-partners-api-openapi.yml
  format: yaml
  label: Orphestra Partners API
  slug: orphestra-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-partners-api-openapi.yml
- filename: orphestra-io-provenance-api-openapi.yml
  format: yaml
  label: Orphestra Provenance API
  slug: orphestra-io-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-provenance-api-openapi.yml
- filename: orphestra-io-qc-pack-api-openapi.yml
  format: yaml
  label: Orphestra Qc Pack API
  slug: orphestra-io-qc-pack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-qc-pack-api-openapi.yml
- filename: orphestra-io-rooms-api-openapi.yml
  format: yaml
  label: Orphestra Rooms API
  slug: orphestra-io-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-rooms-api-openapi.yml
- filename: orphestra-io-splits-api-openapi.yml
  format: yaml
  label: Orphestra Splits API
  slug: orphestra-io-splits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-splits-api-openapi.yml
- filename: orphestra-io-templates-api-openapi.yml
  format: yaml
  label: Orphestra Templates API
  slug: orphestra-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orphestra-io/openapi/orphestra-io-templates-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Orphestra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Orphestra declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: Orphestra
provider_slug: orphestra-io
scheme_count: 6
schemes:
- description: API key (orph_...), workspace passkey (wks_...), or OAuth token (orph_at_...).
  name: bearerAuth
  scheme: bearer
  type: http
- description: 'Sandbox or production API key (accepted interchangeably with Authorization: Bearer).'
  in: header
  name: apiKeyAuth
  param: X-API-Key
  type: apiKey
- description: Creator capability token returned when creating a deal, envelope, delivery room, or sync pack.
  in: header
  name: manageToken
  param: X-Orphestra-Manage-Token
  type: apiKey
- description: Partner token for partner subaccount writes and ledgers.
  in: header
  name: partnerToken
  param: X-Orphestra-Partner-Token
  type: apiKey
- description: Shared secret for server-to-server cloud ingest webhooks.
  in: header
  name: webhookSecret
  param: X-Orphestra-Webhook-Secret
  type: apiKey
- authorization_url: https://orphestra.io/oauth/authorize
  description: OAuth 2.1 with PKCE and dynamic client registration, documented for the MCP server via RFC 9728/8414 metadata.
  flows:
  - authorization_code
  name: oauth2
  pkce: S256
  registration_url: https://orphestra.io/oauth/register
  scopes:
  - orphestra:read
  - orphestra:rooms
  - orphestra:contracts
  - orphestra:payments
  token_url: https://orphestra.io/oauth/token
  type: oauth2
slug: orphestra-io-authentication
source_filename: orphestra-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: openapi/orphestra-io-openapi.yml; https://orphestra.io/security; https://orphestra.io/.well-known/oauth-authorization-server\ndocs: https://orphestra.io/developers\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key (orph_...), workspace passkey (wks_...), or OAuth token (orph_at_...).\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  param: X-API-Key\n  description: 'Sandbox or production API key (accepted interchangeably with Authorization: Bearer).'\n- name: manageToken\n  type: apiKey\n  in: header\n  param: X-Orphestra-Manage-Token\n  description: Creator capability token returned when creating a deal, envelope, delivery room, or sync pack.\n- name: partnerToken\n  type: apiKey\n  in: header\n  param: X-Orphestra-Partner-Token\n  description: Partner token for partner subaccount writes and ledgers.\n- name: webhookSecret\n  type: apiKey\n  in: header\n  param: X-Orphestra-Webhook-Secret\n\
  \  description: Shared secret for server-to-server cloud ingest webhooks.\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_url: https://orphestra.io/oauth/authorize\n  token_url: https://orphestra.io/oauth/token\n  registration_url: https://orphestra.io/oauth/register\n  scopes:\n  - orphestra:read\n  - orphestra:rooms\n  - orphestra:contracts\n  - orphestra:payments\n  description: OAuth 2.1 with PKCE and dynamic client registration, documented for the MCP server via RFC 9728/8414\n    metadata.\nkey_management: Server keys (orph_live_...) carry explicit scopes, expiry dates (1–365 days), SHA-256 hashing at\n  rest, and instant revocation; plaintext shown once (https://orphestra.io/security).\n"
source_yaml_url: https://artifacts.apis.io/orphestra-io/authentication/orphestra-io-authentication.yml
summary_line: 6 schemes
tags:
- Company
- Music
- Audio
- Watermarking
- Digital Rights
- E-Signature
- Royalties
- MCP
---
