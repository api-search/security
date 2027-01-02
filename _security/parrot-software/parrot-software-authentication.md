---
anonymous_access: false
api_key_in: []
api_specs:
- filename: parrot-software-endpoints-api-openapi.yml
  format: yaml
  label: Parrot Software Endpoints API
  slug: parrot-software-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parrot-software/openapi/parrot-software-endpoints-api-openapi.yml
- filename: parrot-software-endpoints-discounts-api-openapi.yml
  format: yaml
  label: Parrot Software Endpoints/Discounts API
  slug: parrot-software-endpoints-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parrot-software/openapi/parrot-software-endpoints-discounts-api-openapi.yml
- filename: parrot-software-endpoints-inventory-management-api-openapi.yml
  format: yaml
  label: Parrot Software Endpoints/Inventory Management API
  slug: parrot-software-endpoints-inventory-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parrot-software/openapi/parrot-software-endpoints-inventory-management-api-openapi.yml
- filename: parrot-software-endpoints-orders-api-openapi.yml
  format: yaml
  label: Parrot Software Endpoints/Orders API
  slug: parrot-software-endpoints-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parrot-software/openapi/parrot-software-endpoints-orders-api-openapi.yml
auth_types: []
description: Authentication uses a private key provided as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Parrot Software Authentication
name_suffix: Authentication
oauth_flows: []
overview: Parrot Software declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Parrot Software
provider_slug: parrot-software
scheme_count: 1
schemes:
- evidence: 'To authenticate your requests add the private key as a Bearer token Authorization: Bearer <private key>'
  header: Authorization
  how_to_obtain: Create a private key via the administrator portal (https://tools.parrotsoftware.io/app/external-api-private-key/private-key-6639093cedc590737f55d2f8) and save it; the key is then used as the Bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: parrot-software-authentication
source_filename: parrot-software-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.parrotsoftware.io/doc-831626.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.parrotsoftware.io/doc-831626.md\nsources:\n- https://developer.parrotsoftware.io/doc-831626.md\n- https://developer.parrotsoftware.io/doc-831626\n- https://developer.parrotsoftware.io/#authentication--usage\ndescription: Authentication uses a private key provided as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'To authenticate your requests add the private key as a Bearer token Authorization: Bearer <private key>'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a private key via the administrator portal (https://tools.parrotsoftware.io/app/external-api-private-key/private-key-6639093cedc590737f55d2f8)\n    and save it; the key is then used as the Bearer token.\ndocs: https://developer.parrotsoftware.io/doc-831626.md\n"
source_yaml_url: https://artifacts.apis.io/parrot-software/authentication/parrot-software-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Point-of-Sale
- Restaurant
- Hospitality
- Inventory
- Payments
- Mexico
- Order
---
