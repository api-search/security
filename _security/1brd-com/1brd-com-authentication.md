---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 1brd-com-openapi-generated.yml
  format: yaml
  label: Radancy Employee Referrals API
  slug: employee-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1brd-com/openapi/_ae-authored/1brd-com-openapi-generated.yml
auth_types:
- oauth2
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Radancy Employee Referrals Authentication
name_suffix: Authentication
oauth_flows: []
overview: Radancy Employee Referrals secures its APIs with oauth2 and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Radancy Employee Referrals
provider_slug: 1brd-com
scheme_count: 2
schemes:
- applies_to: REST API https://api.1brd.com
  client_auth: 'Authorization: Basic {apikey:apisecret base64 encoded}'
  credentials: A Company Administrator generates an API key and API secret within the account settings.
  flow: clientCredentials
  request: grant_type=client_credentials&scope=read%20write
  scopes:
  - read
  - write
  tokenUrl: https://auth.1brd.com/oauth/token
  type: oauth2
  usage: 'Authorization: Bearer youraccesstoken'
- applies_to: SCIM provisioning API (tenant URL https://customer.services.1brd.com/api/customers/{COMPANY ID}/scim/v2/)
  docs: https://docs.1brd.com/#scim-admin-credentials
  note: Bearer token generated in the Employee Referrals application for Microsoft Entra provisioning.
  scheme: bearer
  type: http
slug: 1brd-com-authentication
source_filename: 1brd-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Radancy Employee Referrals authentication\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://docs.1brd.com/#authentication\ndocs: https://docs.1brd.com/#authentication\nschemes:\n- type: oauth2\n  flow: clientCredentials\n  tokenUrl: https://auth.1brd.com/oauth/token\n  scopes:\n  - read\n  - write\n  client_auth: 'Authorization: Basic {apikey:apisecret base64 encoded}'\n  request: grant_type=client_credentials&scope=read%20write\n  credentials: A Company Administrator generates an API key and API secret within the account settings.\n  usage: 'Authorization: Bearer youraccesstoken'\n  applies_to: REST API https://api.1brd.com\n- type: http\n  scheme: bearer\n  applies_to: SCIM provisioning API (tenant URL https://customer.services.1brd.com/api/customers/{COMPANY ID}/scim/v2/)\n  note: Bearer token generated in the Employee Referrals application for Microsoft Entra provisioning.\n  docs: https://docs.1brd.com/#scim-admin-credentials\nsummary: OAuth 2.0 client\
  \ credentials (read/write scopes) for the REST API; a separate SCIM bearer token for Entra provisioning.\n  The docs announce that the authentication base URL moves to https://auth.1brd.com.\n"
source_yaml_url: https://artifacts.apis.io/1brd-com/authentication/1brd-com-authentication.yml
summary_line: oauth2/http · 2 schemes
tags:
- Company
- Employee Referrals
- Recruiting
- HR Tech
- Talent Acquisition
- Webhooks
- SCIM
---
