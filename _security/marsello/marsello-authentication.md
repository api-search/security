---
anonymous_access: false
api_key_in: []
api_specs:
- filename: marsello-account-api-openapi.yml
  format: yaml
  label: Marsello Account API
  slug: marsello-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-account-api-openapi.yml
- filename: marsello-activities-api-openapi.yml
  format: yaml
  label: Marsello Activities API
  slug: marsello-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-activities-api-openapi.yml
- filename: marsello-apps-api-openapi.yml
  format: yaml
  label: Marsello Apps API
  slug: marsello-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-apps-api-openapi.yml
- filename: marsello-checkins-api-openapi.yml
  format: yaml
  label: Marsello Check Ins API
  slug: marsello-checkins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-checkins-api-openapi.yml
- filename: marsello-customerdisplayactivecustomer-api-openapi.yml
  format: yaml
  label: Marsello Customer Display Active Customer API
  slug: marsello-customerdisplayactivecustomer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-customerdisplayactivecustomer-api-openapi.yml
- filename: marsello-customerdisplaysettings-api-openapi.yml
  format: yaml
  label: Marsello Customer Display Settings API
  slug: marsello-customerdisplaysettings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-customerdisplaysettings-api-openapi.yml
- filename: marsello-customers-api-openapi.yml
  format: yaml
  label: Marsello Customers API
  slug: marsello-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-customers-api-openapi.yml
- filename: marsello-devices-api-openapi.yml
  format: yaml
  label: Marsello Devices API
  slug: marsello-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-devices-api-openapi.yml
- filename: marsello-orderdumps-api-openapi.yml
  format: yaml
  label: Marsello Order Dumps API
  slug: marsello-orderdumps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-orderdumps-api-openapi.yml
- filename: marsello-orders-api-openapi.yml
  format: yaml
  label: Marsello Orders API
  slug: marsello-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-orders-api-openapi.yml
- filename: marsello-rewards-api-openapi.yml
  format: yaml
  label: Marsello Rewards API
  slug: marsello-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-rewards-api-openapi.yml
- filename: marsello-stores-api-openapi.yml
  format: yaml
  label: Marsello Stores API
  slug: marsello-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-stores-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Marsello Authentication
name_suffix: Authentication
oauth_flows: []
overview: Marsello declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Marsello
provider_slug: marsello
scheme_count: 1
schemes:
- flow: password
  scopes:
    https://dev.marsello.com/scope/read.all: Read access
    https://dev.marsello.com/scope/write.all: Write access
  tokenUrl: https://marselloexternal.b2clogin.com/marselloexternal.onmicrosoft.com/B2C_1_ROPC/oauth2/v2.0/token
  type: oauth2
slug: marsello-authentication
source_filename: marsello-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-10-27'\nmethod: searched\nsource: https://marsello.readme.io/reference/getting-started-with-marsello-api\nschemes:\n  - type: oauth2\n    flow: password\n    tokenUrl: https://marselloexternal.b2clogin.com/marselloexternal.onmicrosoft.com/B2C_1_ROPC/oauth2/v2.0/token\n    scopes:\n      https://dev.marsello.com/scope/write.all: Write access\n      https://dev.marsello.com/scope/read.all: Read access\n"
source_yaml_url: https://artifacts.apis.io/marsello/authentication/marsello-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Loyalty
- Marketing
- Retail
- Hospitality
---
