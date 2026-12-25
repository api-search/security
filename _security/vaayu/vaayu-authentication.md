---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: vaayu-beta-api-openapi.yml
  format: yaml
  label: Vaayu Beta API
  slug: vaayu-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaayu/openapi/vaayu-beta-api-openapi.yml
- filename: vaayu-product-carbon-footprint-api-openapi.yml
  format: yaml
  label: Vaayu Product Carbon Footprint API
  slug: vaayu-product-carbon-footprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaayu/openapi/vaayu-product-carbon-footprint-api-openapi.yml
- filename: vaayu-shipment-api-openapi.yml
  format: yaml
  label: Vaayu Shipment API
  slug: vaayu-shipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaayu/openapi/vaayu-shipment-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vaayu Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Vaayu secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Vaayu
provider_slug: vaayu
scheme_count: 2
schemes:
- audience: https://api.vaayu.tech/pcf/v1/
  credential_issuance: client_id and client_secret are shared with you securely; "If you would like to use the OAuth 2.0 Authorization Flow, please let us know so we can get you set up."
  description: The OAuth 2.0 Authorization Flow is our recommended approach.
  flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://vaayu.eu.auth0.com/oauth/token
  name: Authorization
  sources:
  - openapi/vaayu-product-carbon-footprint-openapi.yml
  - openapi/vaayu-shipment-v2-openapi.yml
  token_expiry: Access Tokens will expire after a period of time; check expires_in (seconds) or the exp claim (epoch) and refresh before expiry. No lifetime is published.
  token_transport: Access Token passed in the Authorization HTTP header (JWT issued by Auth0)
  type: oauth2
- deprecation: Not supported from v2 onward (per docs).
  description: Signature-based query parameter included with each HTTP request; the full URL is retrieved from https://platform.vaayu.tech/api and must not be changed. "Note that v2 and beyond will not support signature-based authentication."
  in: query
  name: sig
  parameter: sig
  sources:
  - openapi/vaayu-product-carbon-footprint-openapi.yml
  - openapi/vaayu-shipment-v1-openapi.yml
  type: apiKey
slug: vaayu-authentication
source_filename: vaayu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://vaayu.stoplight.io/docs/integration-guide/o5vzkzlegm9om-authentication-and-authorization\n- openapi/vaayu-product-carbon-footprint-openapi.yml\n- openapi/vaayu-shipment-v1-openapi.yml\n- openapi/vaayu-shipment-v2-openapi.yml\ndocs: https://vaayu.stoplight.io/docs/integration-guide/o5vzkzlegm9om-authentication-and-authorization\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - query\n  oauth2_flows:\n  - clientCredentials\n  recommended: oauth2\nsupport_matrix:\n  note: Table copied from the Authentication & Authorization page.\n  rows:\n  - api: Shipment v1\n    oauth2: Supported\n    signature_query_parameter: Supported\n  - api: Shipment v2\n    oauth2: Supported\n    signature_query_parameter: Not Supported\n  - api: PCFv1\n    oauth2: Supported\n    signature_query_parameter: Supported\n  - api: GET requests\n    oauth2: Supported\n    signature_query_parameter: Not Supported\nschemes:\n- name:\
  \ Authorization\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://vaayu.eu.auth0.com/oauth/token\n    scopes: 0\n  audience: https://api.vaayu.tech/pcf/v1/\n  credential_issuance: \"client_id and client_secret are shared with you securely; \\\"If you would like to use the OAuth 2.0 Authorization Flow, please let us know so we can get you set up.\\\"\"\n  token_transport: Access Token passed in the Authorization HTTP header (JWT issued by Auth0)\n  token_expiry: \"Access Tokens will expire after a period of time; check expires_in (seconds) or the exp claim (epoch) and refresh before expiry. No lifetime is published.\"\n  description: \"The OAuth 2.0 Authorization Flow is our recommended approach.\"\n  sources:\n  - openapi/vaayu-product-carbon-footprint-openapi.yml\n  - openapi/vaayu-shipment-v2-openapi.yml\n- name: sig\n  type: apiKey\n  in: query\n  parameter: sig\n  description: \"Signature-based query parameter included with each HTTP request; the full URL\
  \ is retrieved from https://platform.vaayu.tech/api and must not be changed. \\\"Note that v2 and beyond will not support signature-based authentication.\\\"\"\n  deprecation: Not supported from v2 onward (per docs).\n  sources:\n  - openapi/vaayu-product-carbon-footprint-openapi.yml\n  - openapi/vaayu-shipment-v1-openapi.yml\nself_service_signup: false\n"
source_yaml_url: https://artifacts.apis.io/vaayu/authentication/vaayu-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Carbon Accounting
- Sustainability
- Retail
- Fashion
- Life Cycle Assessment
- Emissions
- Climate
---
