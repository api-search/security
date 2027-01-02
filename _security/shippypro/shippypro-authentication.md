---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shippypro-addresses-api-openapi.yml
  format: yaml
  label: Shippypro Addresses API
  slug: shippypro-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-addresses-api-openapi.yml
- filename: shippypro-carriers-api-openapi.yml
  format: yaml
  label: Shippypro Carriers API
  slug: shippypro-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-carriers-api-openapi.yml
- filename: shippypro-dropoff-points-api-openapi.yml
  format: yaml
  label: Shippypro Dropoff Points API
  slug: shippypro-dropoff-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-dropoff-points-api-openapi.yml
- filename: shippypro-manifest-api-openapi.yml
  format: yaml
  label: Shippypro Manifest API
  slug: shippypro-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-manifest-api-openapi.yml
- filename: shippypro-marketplaces-api-openapi.yml
  format: yaml
  label: Shippypro Marketplaces API
  slug: shippypro-marketplaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-marketplaces-api-openapi.yml
- filename: shippypro-monitoring-api-openapi.yml
  format: yaml
  label: Shippypro Monitoring API
  slug: shippypro-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-monitoring-api-openapi.yml
- filename: shippypro-orders-api-openapi.yml
  format: yaml
  label: Shippypro Orders API
  slug: shippypro-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-orders-api-openapi.yml
- filename: shippypro-paperless-api-openapi.yml
  format: yaml
  label: Shippypro Paperless API
  slug: shippypro-paperless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-paperless-api-openapi.yml
- filename: shippypro-pickup-api-openapi.yml
  format: yaml
  label: Shippypro Pickup API
  slug: shippypro-pickup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-pickup-api-openapi.yml
- filename: shippypro-printing-api-openapi.yml
  format: yaml
  label: Shippypro Printing API
  slug: shippypro-printing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-printing-api-openapi.yml
- filename: shippypro-shipments-api-openapi.yml
  format: yaml
  label: Shippypro Shipments API
  slug: shippypro-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-shipments-api-openapi.yml
- filename: shippypro-webhooks-api-openapi.yml
  format: yaml
  label: Shippypro Webhooks API
  slug: shippypro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-webhooks-api-openapi.yml
- filename: shippypro-white-labels-api-openapi.yml
  format: yaml
  label: Shippypro White Labels API
  slug: shippypro-white-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-white-labels-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Shippypro Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shippypro secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Shippypro
provider_slug: shippypro
scheme_count: 1
schemes:
- description: 'Bearer token authentication with your ShippyPro API Key.


    Send the API Key as the token.


    See the **Authentication** section for more information.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/shippypro-openapi.json
  type: http
slug: shippypro-authentication
source_filename: shippypro-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/shippypro-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: |-\n    Bearer token authentication with your ShippyPro API Key.\n\n    Send the API Key as the token.\n\n    See the **Authentication** section for more information.\n  sources:\n  - openapi/shippypro-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/shippypro/authentication/shippypro-authentication.yml
summary_line: http · 1 scheme
tags:
- Shipping
- E-Commerce
- Logistics
- Integration
- Company
---
