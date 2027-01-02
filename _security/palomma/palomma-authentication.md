---
anonymous_access: false
api_key_in: []
api_specs:
- filename: palomma-facturas-api-openapi.yml
  format: yaml
  label: Palomma Facturas API
  slug: palomma-facturas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palomma/openapi/palomma-facturas-api-openapi.yml
- filename: palomma-invoices-api-openapi.yml
  format: yaml
  label: Palomma Invoices API
  slug: palomma-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palomma/openapi/palomma-invoices-api-openapi.yml
- filename: palomma-liquidaciones-api-openapi.yml
  format: yaml
  label: Palomma Liquidaciones API
  slug: palomma-liquidaciones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palomma/openapi/palomma-liquidaciones-api-openapi.yml
- filename: palomma-settlements-api-openapi.yml
  format: yaml
  label: Palomma Settlements API
  slug: palomma-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palomma/openapi/palomma-settlements-api-openapi.yml
auth_types: []
description: Authentication is performed using a Bearer token sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Palomma Authentication
name_suffix: Authentication
oauth_flows: []
overview: Palomma declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Palomma
provider_slug: palomma
scheme_count: 1
schemes:
- evidence: '-H "Authorization: Bearer TU_API_KEY"'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: palomma-authentication
source_filename: palomma-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.palomma.com/es/introduction/quickstart.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.palomma.com/es/introduction/quickstart.md\nsources:\n- https://docs.palomma.com/es/introduction/quickstart.md\n- https://docs.palomma.com/es/introduction/quickstart\n- https://docs.palomma.com/en/introduction/quickstart\ndescription: Authentication is performed using a Bearer token sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '-H \"Authorization: Bearer TU_API_KEY\"'\n  location: header\n  header: Authorization\ndocs: https://docs.palomma.com/es/introduction/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/palomma/authentication/palomma-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Payments
- Real Estate
- Rent Collection
- Invoices
- Settlement
- Colombia
- Fintech
- Webhook
---
