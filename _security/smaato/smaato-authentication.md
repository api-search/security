---
anonymous_access: false
api_key_in: []
api_specs:
- filename: smaato-openapi-generated.yml
  format: yaml
  label: Smaato (Verve Brand+) Publisher Reporting API
  slug: publisher-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smaato/openapi/_ae-authored/smaato-openapi-generated.yml
- filename: smaato-openapi-generated.yml
  format: yaml
  label: Smaato (Verve Brand+) Demand Reporting API
  slug: demand-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smaato/openapi/_ae-authored/smaato-openapi-generated.yml
- filename: smaato-openapi-generated.yml
  format: yaml
  label: Verve Marketplace Deal API
  slug: marketplace-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smaato/openapi/_ae-authored/smaato-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Smaato Authentication
name_suffix: Authentication
oauth_flows: []
overview: Smaato declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Smaato
provider_slug: smaato
scheme_count: 2
schemes:
- applies_to:
  - Publisher Reporting API
  - Demand Reporting API
  description: Reporting API access token (unique per account) passed as the account_auth_token query parameter; 401 INVALID_API_KEY when not found or not authorized, 403 ACCESS_DENIED when not permitted for the business unit.
  in: query
  name: account_auth_token
  parameter: account_auth_token
  source: https://developers-brand.verve.com/reference/publisher-reporting-api
  type: apiKey
- applies_to:
  - Verve Marketplace Deal API
  description: 'Client ID and client secret (obtained from your Account Manager) are exchanged at the token endpoint with grant_type=client_credentials; the access token is sent as Authorization: Bearer <access_token>. Tokens expire after one hour.'
  flow: clientCredentials
  name: oauth2-client-credentials
  scopes: []
  source: https://developers-brand.verve.com/reference/verve-marketplace-deal-api-2
  tokenUrl: https://auth.smaato.com/v2/auth/token/
  type: oauth2
slug: smaato-authentication
source_filename: smaato-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Smaato authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://developers-brand.verve.com/reference/publisher-reporting-api\n- https://developers-brand.verve.com/reference/verve-marketplace-deal-api-2\ndocs: https://developers-brand.verve.com/reference/verve-marketplace-deal-api-2\nschemes:\n- name: account_auth_token\n  type: apiKey\n  in: query\n  parameter: account_auth_token\n  applies_to:\n  - Publisher Reporting API\n  - Demand Reporting API\n  description: Reporting API access token (unique per account) passed as the account_auth_token query parameter; 401 INVALID_API_KEY when not found or not authorized, 403 ACCESS_DENIED when not permitted\n    for the business unit.\n  source: https://developers-brand.verve.com/reference/publisher-reporting-api\n- name: oauth2-client-credentials\n  type: oauth2\n  flow: clientCredentials\n  tokenUrl: https://auth.smaato.com/v2/auth/token/\n  applies_to:\n  - Verve Marketplace Deal API\n  description: 'Client\
  \ ID and client secret (obtained from your Account Manager) are exchanged at the token endpoint with grant_type=client_credentials; the access token is sent as Authorization: Bearer\n    <access_token>. Tokens expire after one hour.'\n  scopes: []\n  source: https://developers-brand.verve.com/reference/verve-marketplace-deal-api-2\n"
source_yaml_url: https://artifacts.apis.io/smaato/authentication/smaato-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Advertising
- AdTech
- Mobile Advertising
- Programmatic
- OpenRTB
- Reporting
- SDK
---
