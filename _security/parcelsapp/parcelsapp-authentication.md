---
anonymous_access: false
api_key_in: []
api_specs:
- filename: parcelsapp-webhooks-api-openapi.yml
  format: yaml
  label: Parcels App Webhooks API
  slug: parcelsapp-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelsapp/openapi/parcelsapp-webhooks-api-openapi.yml
- filename: parcelsapp-account-api-openapi.yml
  format: yaml
  label: Parcels App Account API
  slug: parcelsapp-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelsapp/openapi/parcelsapp-account-api-openapi.yml
- filename: parcelsapp-delivery-estimates-api-openapi.yml
  format: yaml
  label: Parcels App Delivery Estimates API
  slug: parcelsapp-delivery-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelsapp/openapi/parcelsapp-delivery-estimates-api-openapi.yml
- filename: parcelsapp-tracking-api-openapi.yml
  format: yaml
  label: Parcels App Tracking API
  slug: parcelsapp-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelsapp/openapi/parcelsapp-tracking-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Parcels App Authentication
name_suffix: Authentication
oauth_flows: []
overview: Parcels App secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Parcels App
provider_slug: parcelsapp
scheme_count: 1
schemes:
- bearerFormat: API key
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/parcelsapp-openapi.json
  type: http
slug: parcelsapp-authentication
source_filename: parcelsapp-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/parcelsapp-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  sources:\n  - openapi/parcelsapp-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/parcelsapp/authentication/parcelsapp-authentication.yml
summary_line: http · 1 scheme
tags:
- Parcel Tracking
- Shipment Status
- Package Tracking
- Logistics
- Shipping
- Carrier
---
