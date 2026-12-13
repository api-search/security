---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fraudlabs-pro-order-api-openapi.yml
  format: yaml
  label: FraudLabs Pro Order API
  slug: fraudlabs-pro-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fraudlabs-pro/openapi/fraudlabs-pro-order-api-openapi.yml
- filename: fraudlabs-pro-verification-api-openapi.yml
  format: yaml
  label: FraudLabs Pro Verification API
  slug: fraudlabs-pro-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fraudlabs-pro/openapi/fraudlabs-pro-verification-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FraudLabs Pro Authentication
name_suffix: Authentication
oauth_flows: []
overview: FraudLabs Pro declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: FraudLabs Pro
provider_slug: fraudlabs-pro
scheme_count: 2
schemes:
- description: '"key string (required) API license key." Passed as the key parameter on every REST call (query string for GET, request body for POST).'
  in: query-or-body
  name: key
  type: apiKey
- description: Documented in github.com/fraudlabspro/mcp-fraudlabspro README.
  in: header
  name: X-API-Key
  scope: hosted MCP server (https://mcp.fraudlabspro.com/mcp)
  type: apiKey
slug: fraudlabs-pro-authentication
source_filename: fraudlabs-pro-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: FraudLabs Pro authentication\ngenerated: '2026-12-02'\nmethod: searched\nsource: https://www.fraudlabspro.com/developer/api/screen-order\ndocs: https://www.fraudlabspro.com/developer/api/screen-order\nschemes:\n- type: apiKey\n  name: key\n  in: query-or-body\n  description: '\"key string (required) API license key.\" Passed as the key parameter on every REST call (query string for GET, request body for POST).'\n- type: apiKey\n  name: X-API-Key\n  in: header\n  scope: hosted MCP server (https://mcp.fraudlabspro.com/mcp)\n  description: Documented in github.com/fraudlabspro/mcp-fraudlabspro README.\nnote: The provider OpenAPI files declare no securitySchemes; the key is modelled as a required parameter.\n"
source_yaml_url: https://artifacts.apis.io/fraudlabs-pro/authentication/fraudlabs-pro-authentication.yml
summary_line: 2 schemes
tags:
- Security
- Fraud Prevention
- E-Commerce
- Payments
- Risk Scoring
- SMS Verification
- Public APIs
---
