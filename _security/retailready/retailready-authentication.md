---
anonymous_access: false
api_key_in: []
api_specs:
- filename: retailready-authentication-api-openapi.yml
  format: yaml
  label: RetailReady Authentication API
  slug: retailready-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-authentication-api-openapi.yml
- filename: retailready-brands-api-openapi.yml
  format: yaml
  label: RetailReady Brands API
  slug: retailready-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-brands-api-openapi.yml
- filename: retailready-chargebacks-api-openapi.yml
  format: yaml
  label: RetailReady Chargebacks API
  slug: retailready-chargebacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-chargebacks-api-openapi.yml
- filename: retailready-documents-api-openapi.yml
  format: yaml
  label: RetailReady Documents API
  slug: retailready-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-documents-api-openapi.yml
- filename: retailready-facilities-api-openapi.yml
  format: yaml
  label: RetailReady Facilities API
  slug: retailready-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-facilities-api-openapi.yml
- filename: retailready-fintech-api-openapi.yml
  format: yaml
  label: RetailReady Fintech API
  slug: retailready-fintech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-fintech-api-openapi.yml
- filename: retailready-inventory-api-openapi.yml
  format: yaml
  label: RetailReady Inventory API
  slug: retailready-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-inventory-api-openapi.yml
- filename: retailready-item-master-api-openapi.yml
  format: yaml
  label: RetailReady Item Master API
  slug: retailready-item-master-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-item-master-api-openapi.yml
- filename: retailready-orders-api-openapi.yml
  format: yaml
  label: RetailReady Orders API
  slug: retailready-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-orders-api-openapi.yml
- filename: retailready-pos-reports-api-openapi.yml
  format: yaml
  label: RetailReady POS Reports API
  slug: retailready-pos-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-pos-reports-api-openapi.yml
- filename: retailready-retailers-api-openapi.yml
  format: yaml
  label: RetailReady Retailers API
  slug: retailready-retailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-retailers-api-openapi.yml
- filename: retailready-transactions-api-openapi.yml
  format: yaml
  label: RetailReady Transactions API
  slug: retailready-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-transactions-api-openapi.yml
auth_types: []
description: Exchange email and password for a JWT access token
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RetailReady Authentication
name_suffix: Authentication
oauth_flows: []
overview: RetailReady declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RetailReady
provider_slug: retailready
scheme_count: 1
schemes:
- evidence: Exchange email and password for a JWT access token
  header: Authorization
  how_to_obtain: POST https://api.retailreadyai.com/api/auth/token with JSON body containing email and password
  location: header
  name: Bearer
  type: http-bearer
slug: retailready-authentication
source_filename: retailready-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.retailreadyai.com/api-reference/authentication/authenticate.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.retailreadyai.com/api-reference/authentication/authenticate.md\nsources:\n- https://docs.retailreadyai.com/api-reference/authentication/authenticate.md\ndescription: Exchange email and password for a JWT access token\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Exchange email and password for a JWT access token\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://api.retailreadyai.com/api/auth/token with JSON body containing email and password\ndocs: https://docs.retailreadyai.com/api-reference/authentication/authenticate.md\n"
source_yaml_url: https://artifacts.apis.io/retailready/authentication/retailready-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Retail
- Retail Compliance
- EDI
- Logistics
- Warehouse Management
- Chargebacks
- Supply Chain
---
