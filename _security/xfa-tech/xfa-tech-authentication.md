---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xfa-tech-affiliations-api-openapi.yml
  format: yaml
  label: xfa-tech Affiliations API
  slug: xfa-tech-affiliations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-affiliations-api-openapi.yml
- filename: xfa-tech-applications-api-openapi.yml
  format: yaml
  label: xfa-tech Applications API
  slug: xfa-tech-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-applications-api-openapi.yml
- filename: xfa-tech-breach-monitoring-api-openapi.yml
  format: yaml
  label: xfa-tech Breach Monitoring API
  slug: xfa-tech-breach-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-breach-monitoring-api-openapi.yml
- filename: xfa-tech-connect-api-openapi.yml
  format: yaml
  label: xfa-tech Connect API
  slug: xfa-tech-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-connect-api-openapi.yml
- filename: xfa-tech-demo-api-openapi.yml
  format: yaml
  label: xfa-tech Demo API
  slug: xfa-tech-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-demo-api-openapi.yml
- filename: xfa-tech-devices-api-openapi.yml
  format: yaml
  label: xfa-tech Devices API
  slug: xfa-tech-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-devices-api-openapi.yml
- filename: xfa-tech-discountcodes-api-openapi.yml
  format: yaml
  label: xfa-tech Discount Codes API
  slug: xfa-tech-discountcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-discountcodes-api-openapi.yml
- filename: xfa-tech-invitations-api-openapi.yml
  format: yaml
  label: xfa-tech Invitations API
  slug: xfa-tech-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-invitations-api-openapi.yml
- filename: xfa-tech-messaging-api-openapi.yml
  format: yaml
  label: xfa-tech Messaging API
  slug: xfa-tech-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-messaging-api-openapi.yml
- filename: xfa-tech-organizations-api-openapi.yml
  format: yaml
  label: xfa-tech Organizations API
  slug: xfa-tech-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-organizations-api-openapi.yml
- filename: xfa-tech-phishing-configs-api-openapi.yml
  format: yaml
  label: xfa-tech Phishing Configs API
  slug: xfa-tech-phishing-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-phishing-configs-api-openapi.yml
- filename: xfa-tech-referral-api-openapi.yml
  format: yaml
  label: xfa-tech Referral API
  slug: xfa-tech-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-referral-api-openapi.yml
- filename: xfa-tech-roles-api-openapi.yml
  format: yaml
  label: xfa-tech Roles API
  slug: xfa-tech-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-roles-api-openapi.yml
- filename: xfa-tech-shared-signals-api-openapi.yml
  format: yaml
  label: xfa-tech Shared Signals API
  slug: xfa-tech-shared-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-shared-signals-api-openapi.yml
- filename: xfa-tech-snapshots-api-openapi.yml
  format: yaml
  label: xfa-tech Snapshots API
  slug: xfa-tech-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-snapshots-api-openapi.yml
- filename: xfa-tech-transactions-api-openapi.yml
  format: yaml
  label: xfa-tech Transactions API
  slug: xfa-tech-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-transactions-api-openapi.yml
- filename: xfa-tech-usersdetails-api-openapi.yml
  format: yaml
  label: xfa-tech Users Details API
  slug: xfa-tech-usersdetails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xfa-tech/openapi/xfa-tech-usersdetails-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: xfa-tech Authentication
name_suffix: Authentication
oauth_flows: []
overview: xfa-tech secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: xfa-tech
provider_slug: xfa-tech
scheme_count: 1
schemes:
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/xfa-tech-openapi.yml
  type: http
slug: xfa-tech-authentication
source_filename: xfa-tech-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/xfa-tech-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/xfa-tech-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/xfa-tech/authentication/xfa-tech-authentication.yml
summary_line: http · 1 scheme
tags:
- Device Security
- Identity Verification
- BYOD
- MFA
---
