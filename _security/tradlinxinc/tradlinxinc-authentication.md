---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: tradlinxinc-embedded-mapview-api-openapi.yml
  format: yaml
  label: Tradlinx Embedded MapView API
  slug: tradlinxinc-embedded-mapview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-embedded-mapview-api-openapi.yml
- filename: tradlinxinc-port-congestion-api-api-openapi.yml
  format: yaml
  label: Tradlinx Port Congestion API
  slug: tradlinxinc-port-congestion-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-port-congestion-api-api-openapi.yml
- filename: tradlinxinc-references-api-openapi.yml
  format: yaml
  label: Tradlinx References API
  slug: tradlinxinc-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-references-api-openapi.yml
- filename: tradlinxinc-shipment-tracking-apis-api-openapi.yml
  format: yaml
  label: Tradlinx Shipment Tracking APIs API
  slug: tradlinxinc-shipment-tracking-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-shipment-tracking-apis-api-openapi.yml
- filename: tradlinxinc-supply-chain-issue-monitoring-api-api-openapi.yml
  format: yaml
  label: Tradlinx Supply Chain Issue Monitoring API
  slug: tradlinxinc-supply-chain-issue-monitoring-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-supply-chain-issue-monitoring-api-api-openapi.yml
- filename: tradlinxinc-vessel-tracking-api-api-openapi.yml
  format: yaml
  label: Tradlinx Vessel Tracking API
  slug: tradlinxinc-vessel-tracking-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-vessel-tracking-api-api-openapi.yml
- filename: tradlinxinc-webhook-api-openapi.yml
  format: yaml
  label: Tradlinx Webhook API
  slug: tradlinxinc-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradlinxinc/openapi/tradlinxinc-webhook-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Tradlinx Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tradlinx secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Tradlinx
provider_slug: tradlinxinc
scheme_count: 3
schemes:
- description: Client ID issued for API integration
  in: header
  name: txClientId
  parameter: tx-clientid
  sources:
  - openapi/tradlinxinc-openapi.yml
  - https://docs.tradlinx.com/
  type: apiKey
- description: API key for client authentication
  in: header
  name: txApiKey
  parameter: tx-apikey
  sources:
  - openapi/tradlinxinc-openapi.yml
  - https://docs.tradlinx.com/
  type: apiKey
- bearerFormat: JWT
  description: Embedded MapView only. A backend middleware calls the Issue JSON Web Token operation (issueJsonWebToken) with tx-clientid/tx-apikey and hands the JWT to the browser; the docs state 'Client ID and API Key credentials must never be exposed directly to the browser.'
  name: bearerJwt
  operations:
  - issueJsonWebToken
  - bLTrackingLoadEmbeddedMapviewFormPost
  - containerTrackingLoadEmbeddedMapviewFormPost
  - vesselTrackingLoadEmbeddedMapviewFormPost
  scheme: bearer
  sources:
  - openapi/tradlinxinc-openapi.yml
  - https://docs.tradlinx.com/
  type: http
slug: tradlinxinc-authentication
source_filename: tradlinxinc-authentication.yml
source_heading: Authentication Profile
source_url: openapi/tradlinxinc-openapi.yml
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.tradlinx.com/\ndocs: https://docs.tradlinx.com/\nsources:\n- openapi/tradlinxinc-openapi.yml\n- 'https://docs.tradlinx.com/api/collections/55482299/2sBXwqsWYD?segregateAuth=true&versionTag=latest'\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  credential_issuance: sales-provisioned\n  note: \"Getting Started > Common API Guidelines: 'Authentication Headers (required on every request)' tx-clientid and tx-apikey. FAQ: 'Your Client ID and API Key will be issued after the meeting' with the sales team. No self-serve key issuance and no OAuth.\"\nschemes:\n- name: txClientId\n  type: apiKey\n  in: header\n  parameter: tx-clientid\n  description: Client ID issued for API integration\n  sources:\n  - openapi/tradlinxinc-openapi.yml\n  - https://docs.tradlinx.com/\n- name: txApiKey\n  type: apiKey\n  in: header\n  parameter: tx-apikey\n  description: API key for client authentication\n  sources:\n\
  \  - openapi/tradlinxinc-openapi.yml\n  - https://docs.tradlinx.com/\n- name: bearerJwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: \"Embedded MapView only. A backend middleware calls the Issue JSON Web Token operation (issueJsonWebToken) with tx-clientid/tx-apikey and hands the JWT to the browser; the docs state 'Client ID and API Key credentials must never be exposed directly to the browser.'\"\n  operations:\n  - issueJsonWebToken\n  - bLTrackingLoadEmbeddedMapviewFormPost\n  - containerTrackingLoadEmbeddedMapviewFormPost\n  - vesselTrackingLoadEmbeddedMapviewFormPost\n  sources:\n  - openapi/tradlinxinc-openapi.yml\n  - https://docs.tradlinx.com/\nwebhook_auth:\n  inbound_to_customer:\n  - type: http-basic\n    description: \"Tradlinx supports HTTP Basic Authentication by default ... Tradlinx will include the Authorization header in the form Basic {credentials}\"\n  - type: hmac-sha256-signature\n    optional: true\n    headers: [X-Tradlinx-Timestamp, X-Tradlinx-Signature]\n\
  \    secret_prefix: whsec_\n    formula: 'signature = \"v1=\" + hex( HMAC-SHA256( key = signing secret, message = X-Tradlinx-Timestamp + \".\" + request body ) )'\n"
source_yaml_url: https://artifacts.apis.io/tradlinxinc/authentication/tradlinxinc-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Logistics
- Supply Chain
- Shipment Tracking
- Container Tracking
- Vessel Tracking
- Ocean Freight
- Port Congestion
---
