---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fullclass-io-bookings-api-openapi.yml
  format: yaml
  label: FullClass Bookings API
  slug: fullclass-io-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-bookings-api-openapi.yml
- filename: fullclass-io-configuration-api-openapi.yml
  format: yaml
  label: FullClass Configuration API
  slug: fullclass-io-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-configuration-api-openapi.yml
- filename: fullclass-io-courses-api-openapi.yml
  format: yaml
  label: FullClass Courses API
  slug: fullclass-io-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-courses-api-openapi.yml
- filename: fullclass-io-customers-api-openapi.yml
  format: yaml
  label: FullClass Customers API
  slug: fullclass-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-customers-api-openapi.yml
- filename: fullclass-io-diagnostics-api-openapi.yml
  format: yaml
  label: FullClass Diagnostics API
  slug: fullclass-io-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-diagnostics-api-openapi.yml
- filename: fullclass-io-events-api-openapi.yml
  format: yaml
  label: FullClass Events API
  slug: fullclass-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-events-api-openapi.yml
- filename: fullclass-io-gift-cards-api-openapi.yml
  format: yaml
  label: FullClass Gift Cards API
  slug: fullclass-io-gift-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-gift-cards-api-openapi.yml
- filename: fullclass-io-memberships-api-openapi.yml
  format: yaml
  label: FullClass Memberships API
  slug: fullclass-io-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-memberships-api-openapi.yml
- filename: fullclass-io-promo-codes-api-openapi.yml
  format: yaml
  label: FullClass Promo Codes API
  slug: fullclass-io-promo-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-promo-codes-api-openapi.yml
- filename: fullclass-io-referrals-api-openapi.yml
  format: yaml
  label: FullClass Referrals API
  slug: fullclass-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-referrals-api-openapi.yml
- filename: fullclass-io-waitlists-api-openapi.yml
  format: yaml
  label: FullClass Waitlists API
  slug: fullclass-io-waitlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-waitlists-api-openapi.yml
- filename: fullclass-io-webhooks-api-openapi.yml
  format: yaml
  label: FullClass Webhooks API
  slug: fullclass-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FullClass Authentication
name_suffix: Authentication
oauth_flows: []
overview: FullClass secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FullClass
provider_slug: fullclass-io
scheme_count: 2
schemes:
- description: Tenant API key from Admin → API Keys (`pk_...` for public/browser use, `sk_...` for secret/server-side use)
  key_prefixes:
    pk_: 'public key: browsers, widget, embeds, mobile apps; limited by scopes and an allowed-origins list'
    sk_: 'secret key: server code only; full access unless created Restricted'
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/fullclass-io-openapi.yml
  type: http
- client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://app.fullclass.io/oauth/authorize
      pkce: S256
      scopes:
      - reports:read
      tokenUrl: https://app.fullclass.io/oauth/token
  name: MCP OAuth
  revocation: https://app.fullclass.io/oauth/revoke
  sources:
  - https://api.fullclass.io/.well-known/oauth-authorization-server
  - https://app.fullclass.io/.well-known/oauth-protected-resource
  surface: https://app.fullclass.io/mcp
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: fullclass-io-authentication
source_filename: fullclass-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.fullclass.io/help/api-widget.html\n- openapi/fullclass-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  description: Tenant API key from Admin → API Keys (`pk_...` for public/browser use, `sk_...` for secret/server-side use)\n  sources:\n  - openapi/fullclass-io-openapi.yml\n  key_prefixes:\n    pk_: 'public key: browsers, widget, embeds, mobile apps; limited by scopes and an allowed-origins list'\n    sk_: 'secret key: server code only; full access unless created Restricted'\n- name: MCP OAuth\n  type: oauth2\n  surface: https://app.fullclass.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.fullclass.io/oauth/authorize\n      tokenUrl: https://app.fullclass.io/oauth/token\n      pkce: S256\n      scopes:\n      - reports:read\n  revocation: https://app.fullclass.io/oauth/revoke\n  token_endpoint_auth_methods:\n\
  \  - none\n  client_id_metadata_document_supported: true\n  sources:\n  - https://api.fullclass.io/.well-known/oauth-authorization-server\n  - https://app.fullclass.io/.well-known/oauth-protected-resource\ndocs: https://app.fullclass.io/help/api-widget.html\n"
source_yaml_url: https://artifacts.apis.io/fullclass-io/authentication/fullclass-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Booking
- Scheduling
- Classes
- Studio
- Event
- Payments
- Gift Cards
- Membership
- MCP
- Webhook
---
