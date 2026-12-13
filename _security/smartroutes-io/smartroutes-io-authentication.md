---
anonymous_access: false
api_key_in: []
api_specs:
- filename: smartroutes-io-booking-api-openapi.yml
  format: yaml
  label: SmartRoutes Booking API
  slug: smartroutes-io-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-booking-api-openapi.yml
- filename: smartroutes-io-capacities-api-openapi.yml
  format: yaml
  label: SmartRoutes Capacities API
  slug: smartroutes-io-capacities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-capacities-api-openapi.yml
- filename: smartroutes-io-custom-fields-api-openapi.yml
  format: yaml
  label: SmartRoutes Custom Fields API
  slug: smartroutes-io-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-custom-fields-api-openapi.yml
- filename: smartroutes-io-customers-api-openapi.yml
  format: yaml
  label: SmartRoutes Customers API
  slug: smartroutes-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-customers-api-openapi.yml
- filename: smartroutes-io-driver-questionnaires-api-openapi.yml
  format: yaml
  label: SmartRoutes Driver Questionnaires API
  slug: smartroutes-io-driver-questionnaires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-driver-questionnaires-api-openapi.yml
- filename: smartroutes-io-notification-tasks-api-openapi.yml
  format: yaml
  label: SmartRoutes Notification Tasks API
  slug: smartroutes-io-notification-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-notification-tasks-api-openapi.yml
- filename: smartroutes-io-notifications-api-openapi.yml
  format: yaml
  label: SmartRoutes Notifications API
  slug: smartroutes-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-notifications-api-openapi.yml
- filename: smartroutes-io-order-statuses-api-openapi.yml
  format: yaml
  label: SmartRoutes Order Statuses API
  slug: smartroutes-io-order-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-order-statuses-api-openapi.yml
- filename: smartroutes-io-orders-api-openapi.yml
  format: yaml
  label: SmartRoutes Orders API
  slug: smartroutes-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-orders-api-openapi.yml
- filename: smartroutes-io-plans-api-openapi.yml
  format: yaml
  label: SmartRoutes Plans API
  slug: smartroutes-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-plans-api-openapi.yml
- filename: smartroutes-io-proof-of-delivery-api-openapi.yml
  format: yaml
  label: SmartRoutes Proof of Delivery API
  slug: smartroutes-io-proof-of-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-proof-of-delivery-api-openapi.yml
- filename: smartroutes-io-routes-api-openapi.yml
  format: yaml
  label: SmartRoutes Routes API
  slug: smartroutes-io-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-routes-api-openapi.yml
- filename: smartroutes-io-third-parties-api-openapi.yml
  format: yaml
  label: SmartRoutes Third Parties API
  slug: smartroutes-io-third-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-third-parties-api-openapi.yml
- filename: smartroutes-io-vehicles-api-openapi.yml
  format: yaml
  label: SmartRoutes Vehicles API
  slug: smartroutes-io-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-vehicles-api-openapi.yml
- filename: smartroutes-io-webhooks-api-openapi.yml
  format: yaml
  label: SmartRoutes Webhooks API
  slug: smartroutes-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-webhooks-api-openapi.yml
- filename: smartroutes-io-zone-groups-api-openapi.yml
  format: yaml
  label: SmartRoutes Zone Groups API
  slug: smartroutes-io-zone-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartroutes-io/openapi/smartroutes-io-zone-groups-api-openapi.yml
auth_types: []
description: 'SmartRoutes MCP Server uses an API key for authentication. The key can be sent either as a custom header `x-access-key: YOUR_API_KEY` or as a Bearer token in the `Authorization` header.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SmartRoutes Authentication
name_suffix: Authentication
oauth_flows: []
overview: SmartRoutes declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SmartRoutes
provider_slug: smartroutes-io
scheme_count: 2
schemes:
- evidence: 'Header: x-access-key: YOUR_API_KEY'
  header: x-access-key
  how_to_obtain: Generate your API key in Settings > Integrations > SmartRoutes API.
  location: header
  name: API Key
  type: apiKey
- evidence: 'Some hosted platforms, like Mistral Studio, only offer an Authorization field. In that case, use Authorization: Bearer YOUR_API_KEY instead.'
  header: Authorization
  how_to_obtain: Generate your API key in Settings > Integrations > SmartRoutes API.
  location: header
  name: Bearer Token
  type: http-bearer
slug: smartroutes-io-authentication
source_filename: smartroutes-io-authentication.yml
source_heading: Authentication Profile
source_url: https://smartroutes.io/guides/smartroutes-mcp-server/
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://smartroutes.io/guides/smartroutes-mcp-server/\nsources:\n- https://smartroutes.io/guides/smartroutes-mcp-server/\n- https://smartroutes.io/support/getting-started\n- https://smartroutes.io/guides/how-to-setup-recurring-routes/\ndescription: 'SmartRoutes MCP Server uses an API key for authentication. The key can be sent either as a custom header `x-access-key: YOUR_API_KEY`\n  or as a Bearer token in the `Authorization` header.'\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Header: x-access-key: YOUR_API_KEY'\n  location: header\n  header: x-access-key\n  how_to_obtain: Generate your API key in Settings > Integrations > SmartRoutes API.\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'Some hosted platforms, like Mistral Studio, only offer an Authorization field. In that case, use Authorization: Bearer YOUR_API_KEY\n    instead.'\n  location: header\n  header:\
  \ Authorization\n  how_to_obtain: Generate your API key in Settings > Integrations > SmartRoutes API.\nnote: Only one of the two headers should be sent; sending both with different values results in request rejection.\ndocs: https://smartroutes.io/guides/smartroutes-mcp-server/\n"
source_yaml_url: https://artifacts.apis.io/smartroutes-io/authentication/smartroutes-io-authentication.yml
summary_line: 2 schemes
tags:
- Logistics
- Delivery
- Route Planning
- Software-as-a-Service
- Smart Routes
---
