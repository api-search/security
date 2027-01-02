---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mercura-accessories-api-openapi.yml
  format: yaml
  label: Mercura Accessories API
  slug: mercura-accessories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-accessories-api-openapi.yml
- filename: mercura-alternatives-api-openapi.yml
  format: yaml
  label: Mercura Alternatives API
  slug: mercura-alternatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-alternatives-api-openapi.yml
- filename: mercura-articles-api-openapi.yml
  format: yaml
  label: Mercura Articles API
  slug: mercura-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-articles-api-openapi.yml
- filename: mercura-contacts-api-openapi.yml
  format: yaml
  label: Mercura Contacts API
  slug: mercura-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-contacts-api-openapi.yml
- filename: mercura-custom-fields-api-openapi.yml
  format: yaml
  label: Mercura Custom Fields API
  slug: mercura-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-custom-fields-api-openapi.yml
- filename: mercura-customer-article-numbers-api-openapi.yml
  format: yaml
  label: Mercura Customer Article Numbers API
  slug: mercura-customer-article-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-customer-article-numbers-api-openapi.yml
- filename: mercura-customers-api-openapi.yml
  format: yaml
  label: Mercura Customers API
  slug: mercura-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-customers-api-openapi.yml
- filename: mercura-jobs-api-openapi.yml
  format: yaml
  label: Mercura Jobs API
  slug: mercura-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-jobs-api-openapi.yml
- filename: mercura-orders-api-openapi.yml
  format: yaml
  label: Mercura Orders API
  slug: mercura-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-orders-api-openapi.yml
- filename: mercura-projects-api-openapi.yml
  format: yaml
  label: Mercura Projects API
  slug: mercura-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-projects-api-openapi.yml
- filename: mercura-statistics-api-openapi.yml
  format: yaml
  label: Mercura Statistics API
  slug: mercura-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-statistics-api-openapi.yml
- filename: mercura-successors-api-openapi.yml
  format: yaml
  label: Mercura Successors API
  slug: mercura-successors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-successors-api-openapi.yml
- filename: mercura-supplier-requests-api-openapi.yml
  format: yaml
  label: Mercura Supplier Requests API
  slug: mercura-supplier-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-supplier-requests-api-openapi.yml
- filename: mercura-suppliers-api-openapi.yml
  format: yaml
  label: Mercura Suppliers API
  slug: mercura-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-suppliers-api-openapi.yml
- filename: mercura-tenders-api-openapi.yml
  format: yaml
  label: Mercura Tenders API
  slug: mercura-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-tenders-api-openapi.yml
- filename: mercura-unit-conversions-api-openapi.yml
  format: yaml
  label: Mercura Unit Conversions API
  slug: mercura-unit-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-unit-conversions-api-openapi.yml
- filename: mercura-uploads-api-openapi.yml
  format: yaml
  label: Mercura Uploads API
  slug: mercura-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-uploads-api-openapi.yml
- filename: mercura-users-api-openapi.yml
  format: yaml
  label: Mercura Users API
  slug: mercura-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-users-api-openapi.yml
- filename: mercura-webhooks-api-openapi.yml
  format: yaml
  label: Mercura Webhooks API
  slug: mercura-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-webhooks-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Mercura Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mercura declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Mercura
provider_slug: mercura
scheme_count: 1
schemes:
- evidence: 'The API uses bearer tokens issued in the Mercura admin UI under Settings → Integrations → For developers → API . Authorization: Bearer mrc_live_<token>'
  header: Authorization
  how_to_obtain: Issued in the Mercura admin UI under Settings → Integrations → For developers → API
  location: header
  name: Bearer
  type: http-bearer
slug: mercura-authentication
source_filename: mercura-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.mercura.ai/openapi/section/authentication
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.mercura.ai/openapi/section/authentication\nsources:\n- https://docs.mercura.ai/openapi/section/authentication\n- https://docs.mercura.ai/openapi/section/getting-started\n- https://docs.mercura.ai/openapi/section/quickstart\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'The API uses bearer tokens issued in the Mercura admin UI under Settings → Integrations → For developers → API . Authorization: Bearer\n    mrc_live_<token>'\n  location: header\n  header: Authorization\n  how_to_obtain: Issued in the Mercura admin UI under Settings → Integrations → For developers → API\nnote: For multi‑organisation access the same bearer token is sent in the Authorization header and the organisation is specified with the Mercura-Context\n  header.\ndocs: https://docs.mercura.ai/openapi/section/authentication\n"
source_yaml_url: https://artifacts.apis.io/mercura/authentication/mercura-authentication.yml
summary_line: 1 scheme
tags:
- Quote Automation
- Order Processing
- Inside Sales
- ERP Integration
- Technical Wholesale
- Distributor
- Manufacturer
---
