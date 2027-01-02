---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vertical-insure-customer-api-openapi.yml
  format: yaml
  label: Vertical Insure Customer API
  slug: vertical-insure-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-customer-api-openapi.yml
- filename: vertical-insure-document-signatures-api-openapi.yml
  format: yaml
  label: Vertical Insure Document Signatures API
  slug: vertical-insure-document-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-document-signatures-api-openapi.yml
- filename: vertical-insure-events-api-openapi.yml
  format: yaml
  label: Vertical Insure Events API
  slug: vertical-insure-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-events-api-openapi.yml
- filename: vertical-insure-partner-api-openapi.yml
  format: yaml
  label: Vertical Insure Partner API
  slug: vertical-insure-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-partner-api-openapi.yml
- filename: vertical-insure-policies-api-openapi.yml
  format: yaml
  label: Vertical Insure Policies API
  slug: vertical-insure-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-policies-api-openapi.yml
- filename: vertical-insure-products-api-openapi.yml
  format: yaml
  label: Vertical Insure Products API
  slug: vertical-insure-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-products-api-openapi.yml
- filename: vertical-insure-purchase-bind-policies-api-openapi.yml
  format: yaml
  label: Vertical Insure Purchase & Bind Policies API
  slug: vertical-insure-purchase-bind-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-purchase-bind-policies-api-openapi.yml
- filename: vertical-insure-quotes-api-openapi.yml
  format: yaml
  label: Vertical Insure Quotes API
  slug: vertical-insure-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-quotes-api-openapi.yml
- filename: vertical-insure-reports-api-openapi.yml
  format: yaml
  label: Vertical Insure Reports API
  slug: vertical-insure-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-reports-api-openapi.yml
- filename: vertical-insure-room-block-protection-api-openapi.yml
  format: yaml
  label: Vertical Insure Room Block Protection API
  slug: vertical-insure-room-block-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-room-block-protection-api-openapi.yml
- filename: vertical-insure-uploads-api-openapi.yml
  format: yaml
  label: Vertical Insure Uploads API
  slug: vertical-insure-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-uploads-api-openapi.yml
- filename: vertical-insure-webhooks-api-openapi.yml
  format: yaml
  label: Vertical Insure Webhooks API
  slug: vertical-insure-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for Vertical Insure API
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Vertical Insure Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vertical Insure declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Vertical Insure
provider_slug: vertical-insure
scheme_count: 4
schemes:
- evidence: Our API supports authentication with client credentials through the basic authorization scheme.
  header: Authorization
  how_to_obtain: You can generate new credentials within our Partner Portal by navigating to API Keys.
  location: header
  name: Basic Auth
  type: http-basic
- evidence: Our quoting API allows requests to include only the x-api-client-id header.
  header: x-api-client-id
  how_to_obtain: You can generate new credentials within our Partner Portal by navigating to API Keys.
  location: header
  name: Client Id Header
  type: apiKey
- bearer_format: JWT
  evidence: 'OpenAPI securityScheme partner-client-secret: `Authorization` header with value of `Bearer <token>` where `<token>` is a JWT token obtained from `/v1/auth/partner/secret`'
  header: Authorization
  location: header
  name: partner-client-secret
  source: https://api.verticalinsure.com/openapi/vertical-insure-1.0.yml
  type: http-bearer
- evidence: 'OpenAPI securityScheme customer-client-secret (apiKey, in: query, name: id)'
  location: query
  name: customer-client-secret
  parameter: id
  source: https://api.verticalinsure.com/openapi/vertical-insure-1.0.yml
  type: apiKey
slug: vertical-insure-authentication
source_filename: vertical-insure-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.verticalinsure.com/authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.verticalinsure.com/authentication\nsources:\n- https://docs.verticalinsure.com/authentication\n- https://docs.verticalinsure.com/\n- https://api.verticalinsure.com/openapi/vertical-insure-1.0.yml\ndescription: Authentication methods for Vertical Insure API\nschemes:\n- type: http-basic\n  name: Basic Auth\n  evidence: Our API supports authentication with client credentials through the basic authorization scheme.\n  location: header\n  header: Authorization\n  how_to_obtain: You can generate new credentials within our Partner Portal by navigating to API Keys.\n- type: apiKey\n  name: Client Id Header\n  evidence: Our quoting API allows requests to include only the x-api-client-id header.\n  location: header\n  header: x-api-client-id\n  how_to_obtain: You can generate new credentials within our Partner Portal by navigating to API Keys.\n- type: http-bearer\n  name: partner-client-secret\n\
  \  location: header\n  header: Authorization\n  bearer_format: JWT\n  evidence: 'OpenAPI securityScheme partner-client-secret: `Authorization` header with value of `Bearer <token>` where `<token>` is a JWT token obtained from `/v1/auth/partner/secret`'\n  source: https://api.verticalinsure.com/openapi/vertical-insure-1.0.yml\n- type: apiKey\n  name: customer-client-secret\n  location: query\n  parameter: id\n  evidence: 'OpenAPI securityScheme customer-client-secret (apiKey, in: query, name: id)'\n  source: https://api.verticalinsure.com/openapi/vertical-insure-1.0.yml\ndocs: https://docs.verticalinsure.com/authentication\ncredential_modes:\n  test_prefix: test_\n  live_prefix: live_\n  evidence_url: https://docs.verticalinsure.com/testing\n"
source_yaml_url: https://artifacts.apis.io/vertical-insure/authentication/vertical-insure-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Insurance
- Embedded Insurance
- Insurtech
- Vertical SaaS
- Payments
- Webhook
---
