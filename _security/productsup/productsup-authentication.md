---
anonymous_access: false
api_key_in: []
api_specs:
- filename: productsup-batches-api-openapi.yml
  format: yaml
  label: Productsup Batches API
  slug: productsup-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-batches-api-openapi.yml
- filename: productsup-consumer-offsets-api-openapi.yml
  format: yaml
  label: Productsup Consumer Offsets API
  slug: productsup-consumer-offsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-consumer-offsets-api-openapi.yml
- filename: productsup-items-api-openapi.yml
  format: yaml
  label: Productsup Items API
  slug: productsup-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-items-api-openapi.yml
- filename: productsup-products-api-openapi.yml
  format: yaml
  label: Productsup Products API
  slug: productsup-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-products-api-openapi.yml
- filename: productsup-root-endpoint-api-openapi.yml
  format: yaml
  label: Productsup Root endpoint API
  slug: productsup-root-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-root-endpoint-api-openapi.yml
- filename: productsup-streams-api-openapi.yml
  format: yaml
  label: Productsup Streams API
  slug: productsup-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-streams-api-openapi.yml
- filename: productsup-webhooks-api-openapi.yml
  format: yaml
  label: Productsup Webhooks API
  slug: productsup-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-webhooks-api-openapi.yml
auth_types: []
description: Productsup authentication methods as documented
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Productsup Authentication
name_suffix: Authentication
oauth_flows: []
overview: Productsup declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Productsup
provider_slug: productsup
scheme_count: 2
schemes:
- evidence: How to authenticate with the Productsup Stream API using the OAuth 2.0 Client Credentials flow.
  flows:
  - client_credentials
  how_to_obtain: Contact your Productsup Customer Success Manager or Technical Support Team via support@productsup.com to get a client_id and client_secret pair.
  name: OAuth 2.0 Client Credentials
  token_url: https://auth.productsup.com/realms/External-Applications/protocol/openid-connect/token
  type: oauth2
- evidence: 'The token follows this format: client_id:client_secret . Send this value as the X-Auth-Token HTTP header with each request.'
  header: X-Auth-Token
  how_to_obtain: Contact your Productsup account manager to receive a client ID and client secret.
  location: header
  name: X-Auth-Token
  type: http-header
slug: productsup-authentication
source_filename: productsup-authentication.yml
source_heading: Authentication Profile
source_url: https://help.productsup.com/docs/stream-api/authentication
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.productsup.com/docs/stream-api/authentication\nsources:\n- https://help.productsup.com/docs/stream-api/authentication\n- https://help.productsup.com/docs/platform-api/authentication\n- https://help.productsup.com/docs/export-template-management/developer-guides/authentication\n- https://help.productsup.com/docs/help-center/get-started/user-management/two-factor-authentication-2fa-feature\ndescription: Productsup authentication methods as documented\nschemes:\n- type: oauth2\n  name: OAuth 2.0 Client Credentials\n  evidence: How to authenticate with the Productsup Stream API using the OAuth 2.0 Client Credentials flow.\n  flows:\n  - client_credentials\n  token_url: https://auth.productsup.com/realms/External-Applications/protocol/openid-connect/token\n  how_to_obtain: Contact your Productsup Customer Success Manager or Technical Support Team via support@productsup.com\
  \ to get a client_id and\n    client_secret pair.\n- type: http-header\n  name: X-Auth-Token\n  evidence: 'The token follows this format: client_id:client_secret . Send this value as the X-Auth-Token HTTP header with each request.'\n  location: header\n  header: X-Auth-Token\n  how_to_obtain: Contact your Productsup account manager to receive a client ID and client secret.\ndocs: https://help.productsup.com/docs/stream-api/authentication\n"
source_yaml_url: https://artifacts.apis.io/productsup/authentication/productsup-authentication.yml
summary_line: 2 schemes
tags:
- Feed Management
- Content Syndication
- Commerce Platform
- Product Data
- Advertising
- Marketplace
- AI Channels
- Supplier Onboarding
---
