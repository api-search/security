---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postman.yaml
  format: yaml
  label: POP Cloud API
  slug: pop-cloud-api
  spec_type: Postman
  url: https://www.postman.com/getpopapi/pop-api-public-docs/
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: POP Authentication
name_suffix: Authentication
oauth_flows: []
overview: POP declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: POP
provider_slug: popapi-io
scheme_count: 5
schemes:
- applies_to: POP Cloud API (https://popapi.io/wp-json/api/v2/)
  in: header
  name: licenseKeyHeader
  parameter: X-API-Key
  preferred: true
  type: apiKey
  verify: 'GET /wp-json/api/v2/account-profile returns "authenticated": true'
- deprecated: true
  in: query
  name: licenseKeyBodyOrQuery
  note: license_key in the body/query is also accepted, but deprecated.
  parameter: license_key
  type: apiKey
- applies_to: Onboarding API (onboarding/v1)
  in: header
  name: onboardingToken
  note: Returned by POST /verify-otp, valid for 1800 seconds; also accepted as query param onboarding_token. Not a permanent credential.
  parameter: X-Onboarding-Token
  type: apiKey
- applies_to: Remote MCP server https://mcp.popapi.io/mcp
  name: mcpBearer
  note: 'Authorization: Bearer <license_key>; missing/malformed header returns 401 unauthorized_user before calling POP.'
  scheme: bearer
  type: http
- applies_to: POST /create-zugferd payload-only generation via RapidAPI
  in: header
  name: rapidApiKey
  note: Documented on the ZUGFeRD page; payload must contain every required field explicitly.
  parameter: X-RapidAPI-Key
  type: apiKey
slug: popapi-io-authentication
source_filename: popapi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.popapi.io/en/api/overview\n- https://docs.popapi.io/en/guides/getting-started/get-your-license-key\n- https://docs.popapi.io/en/api/onboarding\n- https://docs.popapi.io/en/guides/integrations/mcp-remote\n- https://docs.popapi.io/en/guides/getting-started/anonymous-generation\ndocs: https://docs.popapi.io/en/api/overview\nsummary: 'API-key authentication: send the account license_key in the X-API-Key header (preferred); license_key in body/query\n  is accepted but deprecated. Keys are obtained from Account > API after OTP login, multiple keys per account are allowed,\n  and GET /account-profile verifies a key. Anonymous calls without a key are allowed for local generation only, up to 1000\n  generations per month per site.'\nschemes:\n- name: licenseKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  preferred: true\n  applies_to: POP Cloud API (https://popapi.io/wp-json/api/v2/)\n  verify: 'GET\
  \ /wp-json/api/v2/account-profile returns \"authenticated\": true'\n- name: licenseKeyBodyOrQuery\n  type: apiKey\n  in: query\n  parameter: license_key\n  deprecated: true\n  note: license_key in the body/query is also accepted, but deprecated.\n- name: onboardingToken\n  type: apiKey\n  in: header\n  parameter: X-Onboarding-Token\n  applies_to: Onboarding API (onboarding/v1)\n  note: Returned by POST /verify-otp, valid for 1800 seconds; also accepted as query param onboarding_token. Not a permanent\n    credential.\n- name: mcpBearer\n  type: http\n  scheme: bearer\n  applies_to: Remote MCP server https://mcp.popapi.io/mcp\n  note: 'Authorization: Bearer <license_key>; missing/malformed header returns 401 unauthorized_user before calling POP.'\n- name: rapidApiKey\n  type: apiKey\n  in: header\n  parameter: X-RapidAPI-Key\n  applies_to: POST /create-zugferd payload-only generation via RapidAPI\n  note: Documented on the ZUGFeRD page; payload must contain every required field explicitly.\n"
source_yaml_url: https://artifacts.apis.io/popapi-io/authentication/popapi-io-authentication.yml
summary_line: 5 schemes
tags:
- Company
- E-Invoicing
- Invoicing
- Tax Compliance
- Peppol
- FatturaPA
- KSeF
- ZUGFeRD
- E-Commerce
- MCP
---
