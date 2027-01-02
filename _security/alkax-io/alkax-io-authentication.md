---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: alkax-io-alkax-api-api-openapi.yml
  format: yaml
  label: Alkax Alkax.Api API
  slug: alkax-io-alkax-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-alkax-api-api-openapi.yml
- filename: alkax-io-delivery-developer-api-api-openapi.yml
  format: yaml
  label: Alkax Delivery Developer API
  slug: alkax-io-delivery-developer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-delivery-developer-api-api-openapi.yml
- filename: alkax-io-delivery-intelligence-merchant-api-api-openapi.yml
  format: yaml
  label: Alkax Delivery Intelligence - Merchant API
  slug: alkax-io-delivery-intelligence-merchant-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-delivery-intelligence-merchant-api-api-openapi.yml
- filename: alkax-io-delivery-returns-api-api-openapi.yml
  format: yaml
  label: Alkax Delivery Returns API
  slug: alkax-io-delivery-returns-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-delivery-returns-api-api-openapi.yml
- filename: alkax-io-developer-sandbox-api-openapi.yml
  format: yaml
  label: Alkax Developer Sandbox API
  slug: alkax-io-developer-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-developer-sandbox-api-openapi.yml
- filename: alkax-io-digital-address-network-api-openapi.yml
  format: yaml
  label: Alkax Digital Address Network API
  slug: alkax-io-digital-address-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-digital-address-network-api-openapi.yml
- filename: alkax-io-returnproofassetendpoints-api-openapi.yml
  format: yaml
  label: Alkax Return Proof Asset Endpoints API
  slug: alkax-io-returnproofassetendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-returnproofassetendpoints-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Alkax Authentication
name_suffix: Authentication
oauth_flows: []
overview: Alkax secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Alkax
provider_slug: alkax-io
scheme_count: 2
schemes:
- description: JWT Authorization header using the Bearer scheme. Enter 'Bearer' [space] and then your token in the text input below.
  in: header
  name: Bearer
  notes:
  - User-session bearer access token issued after supported sign-in (password, passkey, enabled identity provider); for actions on behalf of a user, not long-running server integrations.
  - Declared in the spec but applied to no operation in the published developer API.
  parameter: Authorization
  sources:
  - openapi/alkax-io-openapi.yml
  type: apiKey
- description: Developer project environment credential. Enter the key without a Bearer prefix.
  format: ak_test_<key-id>.<secret>
  in: header
  key_prefixes:
    production: ak_live_
    sandbox: ak_test_
  name: DeveloperKey
  notes:
  - The full secret is displayed only when the credential is issued or rotated; Alkax retains only the key identifier and a derived secret hash.
  - The Free plan can issue and use Sandbox credentials; a paid subscription is required to issue, rotate, or use Production credentials.
  - Rotation creates a replacement credential; revocation, expiry, project suspension and environment suspension invalidate subsequent requests.
  parameter: X-Alkax-Key
  scopes:
  - places:read
  - geocode:read
  - delivery:read
  - delivery:write
  sources:
  - openapi/alkax-io-openapi.yml
  type: apiKey
  used_by: every operation in the published OpenAPI
slug: alkax-io-authentication
source_filename: alkax-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.alkax.io/getting-started/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: Bearer\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: JWT Authorization header using the Bearer scheme. Enter 'Bearer' [space] and then your token in the text input below.\n  sources:\n  - openapi/alkax-io-openapi.yml\n  notes:\n  - User-session bearer access token issued after supported sign-in (password, passkey, enabled identity provider); for actions on behalf of a user, not long-running\n    server integrations.\n  - Declared in the spec but applied to no operation in the published developer API.\n- name: DeveloperKey\n  type: apiKey\n  in: header\n  parameter: X-Alkax-Key\n  description: Developer project environment credential. Enter the key without a Bearer prefix.\n  sources:\n  - openapi/alkax-io-openapi.yml\n  key_prefixes:\n    sandbox: ak_test_\n    production:\
  \ ak_live_\n  format: ak_test_<key-id>.<secret>\n  scopes:\n  - places:read\n  - geocode:read\n  - delivery:read\n  - delivery:write\n  notes:\n  - The full secret is displayed only when the credential is issued or rotated; Alkax retains only the key identifier and a derived secret hash.\n  - The Free plan can issue and use Sandbox credentials; a paid subscription is required to issue, rotate, or use Production credentials.\n  - Rotation creates a replacement credential; revocation, expiry, project suspension and environment suspension invalidate subsequent requests.\n  used_by: every operation in the published OpenAPI\ndocs: https://docs.alkax.io/getting-started/authentication\nderived_from: openapi/alkax-io-openapi.yml\nstatus_semantics:\n  '401': missing, malformed, invalid, expired, or revoked credential\n  '403': authenticated request without permission for that operation\n"
source_yaml_url: https://artifacts.apis.io/alkax-io/authentication/alkax-io-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Addressing
- Geocoding
- Plus Codes
- Delivery
- Logistics
- Returns
- Africa
- MCP
---
