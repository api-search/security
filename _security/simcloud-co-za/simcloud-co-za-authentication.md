---
anonymous_access: false
api_key_in: []
api_specs:
- filename: simcloud-co-za-airtime-api-openapi.yml
  format: yaml
  label: SIMcloud Airtime API
  slug: simcloud-co-za-airtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-airtime-api-openapi.yml
- filename: simcloud-co-za-balance-api-openapi.yml
  format: yaml
  label: SIMcloud Balance API
  slug: simcloud-co-za-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-balance-api-openapi.yml
- filename: simcloud-co-za-data-api-openapi.yml
  format: yaml
  label: SIMcloud Data API
  slug: simcloud-co-za-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-data-api-openapi.yml
- filename: simcloud-co-za-electricity-api-openapi.yml
  format: yaml
  label: SIMcloud Electricity API
  slug: simcloud-co-za-electricity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-electricity-api-openapi.yml
- filename: simcloud-co-za-network-lookup-api-openapi.yml
  format: yaml
  label: SIMcloud Network Lookup API
  slug: simcloud-co-za-network-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-network-lookup-api-openapi.yml
- filename: simcloud-co-za-registration-api-openapi.yml
  format: yaml
  label: SIMcloud Registration API
  slug: simcloud-co-za-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-registration-api-openapi.yml
- filename: simcloud-co-za-sms-api-openapi.yml
  format: yaml
  label: SIMcloud SMS API
  slug: simcloud-co-za-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-sms-api-openapi.yml
- filename: simcloud-co-za-transaction-history-api-openapi.yml
  format: yaml
  label: SIMcloud Transaction History API
  slug: simcloud-co-za-transaction-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-transaction-history-api-openapi.yml
- filename: simcloud-co-za-vas-api-openapi.yml
  format: yaml
  label: SIMcloud VAS API
  slug: simcloud-co-za-vas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-vas-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SIMcloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: SIMcloud declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SIMcloud
provider_slug: simcloud-co-za
scheme_count: 1
schemes:
- authorize_url: https://simcloud.co.za/oauth/authorize.php
  evidence: '"authorization_endpoint":"https://simcloud.co.za/oauth/authorize.php"'
  flows:
  - authorization_code
  how_to_obtain: Obtain client credentials by registering at the registration endpoint https://simcloud.co.za/oauth/register.php.
  name: OAuth2
  scopes:
  - api
  - reports:read
  token_url: https://simcloud.co.za/oauth/token.php
  type: oauth2
slug: simcloud-co-za-authentication
source_filename: simcloud-co-za-authentication.yml
source_heading: Authentication Profile
source_url: https://simcloud.co.za/.well-known/oauth-protected-resource
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://simcloud.co.za/.well-known/oauth-protected-resource\nsources:\n- https://simcloud.co.za/.well-known/oauth-protected-resource\n- https://simcloud.co.za/.well-known/oauth-authorization-server\n- https://simcloud.co.za/\n- https://simcloud.co.za/mcp-reporting.php\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: '\"authorization_endpoint\":\"https://simcloud.co.za/oauth/authorize.php\"'\n  flows:\n  - authorization_code\n  token_url: https://simcloud.co.za/oauth/token.php\n  authorize_url: https://simcloud.co.za/oauth/authorize.php\n  scopes:\n  - api\n  - reports:read\n  how_to_obtain: Obtain client credentials by registering at the registration endpoint https://simcloud.co.za/oauth/register.php.\ndocs: https://simcloud.co.za/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/simcloud-co-za/authentication/simcloud-co-za-authentication.yml
summary_line: 1 scheme
tags:
- Telecommunications
- South Africa
- Bulk Recharge
- Payments
---
