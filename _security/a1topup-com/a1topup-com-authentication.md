---
anonymous_access: false
api_key_in: []
api_specs:
- filename: a1topup-com-openapi-generated.yml
  format: yaml
  label: A1Topup Recharge API
  slug: recharge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a1topup-com/openapi/_ae-authored/a1topup-com-openapi-generated.yml
- filename: a1topup-com-a1-plan-api-openapi-generated.yml
  format: yaml
  label: A1 Plan API
  slug: a1-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a1topup-com/openapi/_ae-authored/a1topup-com-a1-plan-api-openapi-generated.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: A1Topup Authentication
name_suffix: Authentication
oauth_flows: []
overview: A1Topup secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: A1Topup
provider_slug: a1topup-com
scheme_count: 2
schemes:
- api: A1Topup Recharge API
  description: 'Your API token (create it in your panel: Developer > API Token), confirmed with a WhatsApp OTP. Keep your token secret like a password. If you made a new token, the old one stops working.'
  in: query
  ip_whitelist: required for live calls (Developer > Whitelist IP); the sandbox works from any IP
  legacy: The GitHub Postman collection still uses username and pwd query parameters with an /authentication call.
  name: token
  parameter: token
  transport_note: Send requests from your server only. POST is recommended so your token does not appear in server logs.
  type: apiKey
- api: A1 Plan API
  description: Your account username, issued at signup, and your API password, sent as query parameters from a whitelisted server IP (up to 10) after e-KYC and with an active subscription.
  in: query
  name: username-pwd
  parameter: username + pwd
  type: apiKey
slug: a1topup-com-authentication
source_filename: a1topup-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: A1Topup authentication\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://a1topup.com/api/recharge-api-integration\ndocs: https://a1topup.com/api/recharge-api-integration\nsummary: Both APIs authenticate with credentials in query or form parameters, gated by a server-IP whitelist. The Recharge API uses a single API token; A1 Plan API uses username and password.\nschemes:\n- name: token\n  api: A1Topup Recharge API\n  type: apiKey\n  in: query\n  parameter: token\n  description: 'Your API token (create it in your panel: Developer > API Token), confirmed with a WhatsApp OTP. Keep your token secret like a password. If you made a new token, the old one stops working.'\n  transport_note: Send requests from your server only. POST is recommended so your token does not appear in server logs.\n  ip_whitelist: required for live calls (Developer > Whitelist IP); the sandbox works from any IP\n  legacy: The GitHub Postman collection still uses username and pwd query parameters\
  \ with an /authentication call.\n- name: username-pwd\n  api: A1 Plan API\n  type: apiKey\n  in: query\n  parameter: username + pwd\n  description: Your account username, issued at signup, and your API password, sent as query parameters from a whitelisted server IP (up to 10) after e-KYC and with an active subscription.\nonboarding:\n  self_serve: false\n  steps:\n  - Buy a plan and complete KYC. You receive your panel login (mobile number + password) on WhatsApp and email.\n  - Whitelist your server IP and set callback URL\n  - Create your API token\ndocs_all:\n- https://a1topup.com/api/recharge-api-integration\n- https://a1planapi.com/documentation\n- https://a1planapi.com/security\n"
source_yaml_url: https://artifacts.apis.io/a1topup-com/authentication/a1topup-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Recharge
- Mobile Recharge
- Bill Payments
- BBPS
- DTH
- FASTag
- Telecom
- Payments
- India
---
