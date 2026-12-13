---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: estes-express-lines-api-key-api-openapi.yml
  format: yaml
  label: Estes Express Lines API Key API
  slug: estes-express-lines-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-api-key-api-openapi.yml
- filename: estes-express-lines-authentication-api-openapi.yml
  format: yaml
  label: Estes Express Lines Authentication API
  slug: estes-express-lines-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-authentication-api-openapi.yml
- filename: estes-express-lines-bol-api-openapi.yml
  format: yaml
  label: Estes Express Lines BOL API
  slug: estes-express-lines-bol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-bol-api-openapi.yml
- filename: estes-express-lines-images-api-openapi.yml
  format: yaml
  label: Estes Express Lines Images API
  slug: estes-express-lines-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-images-api-openapi.yml
- filename: estes-express-lines-invoice-api-openapi.yml
  format: yaml
  label: Estes Express Lines Invoice API
  slug: estes-express-lines-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-invoice-api-openapi.yml
- filename: estes-express-lines-pickup-api-openapi.yml
  format: yaml
  label: Estes Express Lines Pickup API
  slug: estes-express-lines-pickup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-pickup-api-openapi.yml
- filename: estes-express-lines-pickup-subscription-api-openapi.yml
  format: yaml
  label: Estes Express Lines Pickup Subscription API
  slug: estes-express-lines-pickup-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-pickup-subscription-api-openapi.yml
- filename: estes-express-lines-rate-quote-api-openapi.yml
  format: yaml
  label: Estes Express Lines Rate Quote API
  slug: estes-express-lines-rate-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-rate-quote-api-openapi.yml
- filename: estes-express-lines-routeguides-api-openapi.yml
  format: yaml
  label: Estes Express Lines Route Guides API
  slug: estes-express-lines-routeguides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-routeguides-api-openapi.yml
- filename: estes-express-lines-shipment-subscription-api-openapi.yml
  format: yaml
  label: Estes Express Lines Shipment Subscription API
  slug: estes-express-lines-shipment-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-shipment-subscription-api-openapi.yml
- filename: estes-express-lines-shipment-tracking-api-openapi.yml
  format: yaml
  label: Estes Express Lines Shipment Tracking API
  slug: estes-express-lines-shipment-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-shipment-tracking-api-openapi.yml
- filename: estes-express-lines-shipments-api-openapi.yml
  format: yaml
  label: Estes Express Lines Shipments API
  slug: estes-express-lines-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-shipments-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Estes Express Lines Authentication
name_suffix: Authentication
oauth_flows: []
overview: Estes Express Lines secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Estes Express Lines
provider_slug: estes-express-lines
scheme_count: 3
schemes:
- name: BasicAuth
  scheme: basic
  sources:
  - openapi/estes-express-lines-openapi.yml
  type: http
- description: Unique identifier provided to the client by Estes Express.
  in: header
  name: ApiKeyAuth
  parameter: apikey
  sources:
  - openapi/estes-express-lines-openapi.yml
  type: apiKey
- bearerFormat: JWT
  description: Token returned by the authentication API for the user.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/estes-express-lines-openapi.yml
  type: http
slug: estes-express-lines-authentication
source_filename: estes-express-lines-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/estes-express-lines-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BasicAuth\n  type: http\n  scheme: basic\n  sources:\n  - openapi/estes-express-lines-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: apikey\n  description: Unique identifier provided to the client by Estes Express.\n  sources:\n  - openapi/estes-express-lines-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Token returned by the authentication API for the user.\n  sources:\n  - openapi/estes-express-lines-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/estes-express-lines/authentication/estes-express-lines-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Freight
- Logistics
- Shipping
- LTL
---
