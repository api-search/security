---
anonymous_access: false
api_key_in: []
api_specs:
- filename: getrenta-io-api-openapi-generated.yml
  format: yaml
  label: Renta API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrenta-io/openapi/_ae-authored/getrenta-io-api-openapi-generated.yml
- filename: getrenta-io-core-openapi-generated.yml
  format: yaml
  label: Renta core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrenta-io/openapi/_ae-authored/getrenta-io-core-openapi-generated.yml
- filename: getrenta-io-storefront-openapi-generated.yml
  format: yaml
  label: Renta Storefront API
  slug: storefront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrenta-io/openapi/_ae-authored/getrenta-io-storefront-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Renta Authentication
name_suffix: Authentication
oauth_flows: []
overview: Renta declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Renta
provider_slug: getrenta-io
scheme_count: 3
schemes:
- header: 'Authorization: Bearer renta_sk_live_...'
  name: Secret key
  prefixes:
  - renta_sk_live_
  - renta_sk_test_
  scheme: bearer
  type: http
  use: server only; every endpoint (partner keys limited to availability:read / bookings:read)
- name: Publishable key
  prefixes:
  - renta_pk_live_
  - renta_pk_test_
  scheme: bearer
  type: http
  use: browsers and mobile apps; Storefront API only (storefront:read)
- authorization_url: https://getrenta.io/oauth/authorize
  docs: https://getrenta.io/docs/guides/ai-connector
  flow: authorization_code with PKCE S256 and refresh_token
  name: MCP connector OAuth
  registration_url: https://getrenta.io/api/oauth/register
  token_url: https://getrenta.io/api/oauth/token
  type: oauth2
  use: https://getrenta.io/api/mcp
slug: getrenta-io-authentication
source_filename: getrenta-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://getrenta.io/docs/guides/authentication\ndocs: https://getrenta.io/docs/guides/authentication\nschemes:\n- type: http\n  scheme: bearer\n  name: Secret key\n  header: 'Authorization: Bearer renta_sk_live_...'\n  prefixes:\n  - renta_sk_live_\n  - renta_sk_test_\n  use: server only; every endpoint (partner keys limited to availability:read / bookings:read)\n- type: http\n  scheme: bearer\n  name: Publishable key\n  prefixes:\n  - renta_pk_live_\n  - renta_pk_test_\n  use: browsers and mobile apps; Storefront API only (storefront:read)\n- type: oauth2\n  name: MCP connector OAuth\n  flow: authorization_code with PKCE S256 and refresh_token\n  authorization_url: https://getrenta.io/oauth/authorize\n  token_url: https://getrenta.io/api/oauth/token\n  registration_url: https://getrenta.io/api/oauth/register\n  use: https://getrenta.io/api/mcp\n  docs: https://getrenta.io/docs/guides/ai-connector\nkey_management: Owners and\
  \ managers create and revoke keys in Settings -> Integrations -> API Keys; the full key is shown\n  once. Rotate by creating a new key, switching, then revoking the old one.\nenvironments: Test and live keys share base URL https://api.getrenta.io/v1 and act on the same real data; a test key is not\n  a sandbox.\n"
source_yaml_url: https://artifacts.apis.io/getrenta-io/authentication/getrenta-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Rentals
- Booking
- Fleet Management
- Payments
- Waivers
- Outdoor Recreation
- MCP
- Webhook
---
