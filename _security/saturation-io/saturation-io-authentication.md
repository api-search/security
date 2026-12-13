---
anonymous_access: false
api_key_in: []
api_specs:
- filename: saturation-io-budget-api-openapi.yml
  format: yaml
  label: Saturation Budget API
  slug: saturation-io-budget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-budget-api-openapi.yml
- filename: saturation-io-comments-api-openapi.yml
  format: yaml
  label: Saturation Comments API
  slug: saturation-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-comments-api-openapi.yml
- filename: saturation-io-connections-api-openapi.yml
  format: yaml
  label: Saturation Connections API
  slug: saturation-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-connections-api-openapi.yml
- filename: saturation-io-contacts-api-openapi.yml
  format: yaml
  label: Saturation Contacts API
  slug: saturation-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-contacts-api-openapi.yml
- filename: saturation-io-documents-api-openapi.yml
  format: yaml
  label: Saturation Documents API
  slug: saturation-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-documents-api-openapi.yml
- filename: saturation-io-library-api-openapi.yml
  format: yaml
  label: Saturation Library API
  slug: saturation-io-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-library-api-openapi.yml
- filename: saturation-io-meta-api-openapi.yml
  format: yaml
  label: Saturation Meta API
  slug: saturation-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-meta-api-openapi.yml
- filename: saturation-io-payment-requests-api-openapi.yml
  format: yaml
  label: Saturation Payment Requests API
  slug: saturation-io-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-payment-requests-api-openapi.yml
- filename: saturation-io-payments-api-openapi.yml
  format: yaml
  label: Saturation Payments API
  slug: saturation-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-payments-api-openapi.yml
- filename: saturation-io-projects-api-openapi.yml
  format: yaml
  label: Saturation Projects API
  slug: saturation-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-projects-api-openapi.yml
- filename: saturation-io-purchase-orders-api-openapi.yml
  format: yaml
  label: Saturation Purchase Orders API
  slug: saturation-io-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-purchase-orders-api-openapi.yml
- filename: saturation-io-search-api-openapi.yml
  format: yaml
  label: Saturation Search API
  slug: saturation-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-search-api-openapi.yml
- filename: saturation-io-spaces-api-openapi.yml
  format: yaml
  label: Saturation Spaces API
  slug: saturation-io-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-spaces-api-openapi.yml
- filename: saturation-io-transactions-api-openapi.yml
  format: yaml
  label: Saturation Transactions API
  slug: saturation-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-transactions-api-openapi.yml
- filename: saturation-io-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Saturation Webhook Subscriptions API
  slug: saturation-io-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-webhook-subscriptions-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Saturation Authentication
name_suffix: Authentication
oauth_flows: []
overview: Saturation declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Saturation
provider_slug: saturation-io
scheme_count: 1
schemes:
- evidence: The API authenticates with a personal token sent in the `Authorization` header.
  header: Authorization
  how_to_obtain: Create a personal token in Saturation under Settings > Developers > API.
  location: header
  name: Bearer token
  type: http-bearer
slug: saturation-io-authentication
source_filename: saturation-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.saturation.io/authentication.md
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.saturation.io/authentication.md\nsources:\n- https://docs.saturation.io/authentication.md\n- https://docs.saturation.io/getting-started.md\n- https://docs.saturation.io/quickstart.md\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: The API authenticates with a personal token sent in the `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a personal token in Saturation under Settings > Developers > API.\ndocs: https://docs.saturation.io/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/saturation-io/authentication/saturation-io-authentication.yml
summary_line: 1 scheme
tags:
- Film
- Production
- Finance
- Software-as-a-Service
- Media
---
