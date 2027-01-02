---
anonymous_access: false
api_key_in: []
api_specs:
- filename: poweredbylight-com-accounts-api-openapi.yml
  format: yaml
  label: Light Accounts API
  slug: poweredbylight-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-accounts-api-openapi.yml
- filename: poweredbylight-com-contracts-api-openapi.yml
  format: yaml
  label: Light Contracts API
  slug: poweredbylight-com-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-contracts-api-openapi.yml
- filename: poweredbylight-com-details-api-openapi.yml
  format: yaml
  label: Light Details API
  slug: poweredbylight-com-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-details-api-openapi.yml
- filename: poweredbylight-com-devices-api-openapi.yml
  format: yaml
  label: Light Devices API
  slug: poweredbylight-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-devices-api-openapi.yml
- filename: poweredbylight-com-enrollments-api-openapi.yml
  format: yaml
  label: Light Enrollments API
  slug: poweredbylight-com-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-enrollments-api-openapi.yml
- filename: poweredbylight-com-locations-api-openapi.yml
  format: yaml
  label: Light Locations API
  slug: poweredbylight-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-locations-api-openapi.yml
- filename: poweredbylight-com-usage-profiles-api-openapi.yml
  format: yaml
  label: Light Usage Profiles API
  slug: poweredbylight-com-usage-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poweredbylight-com/openapi/poweredbylight-com-usage-profiles-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Light Authentication
name_suffix: Authentication
oauth_flows: []
overview: Light secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Light
provider_slug: poweredbylight-com
scheme_count: 2
schemes:
- applies_to: /v1/app/*
  description: AppTokens are used for privileged APIs such as creating new Accounts for your App, editing sensitive account details and generating AccountTokens. Keep them server-side.
  lifetime: long-lived, generated per App in the Light dashboard
  name: ServerTokenAuth
  scheme: bearer
  sources:
  - openapi/poweredbylight-com-openapi.yml
  - https://docs.light.dev/authentication
  token: AppToken
  type: http
- applies_to: /v1/account/*
  description: Per-account token generated with the AppToken, safe to hand to a frontend client that refreshes it periodically.
  issued_by: apps_api_app_account_create_account_token (POST /v1/app/accounts/{account_uuid}/token)
  lifetime: AccountTokens are not long-lived and will expire after 60 minutes (or at the expires_at timestamp returned)
  name: AccountTokenAuth
  scheme: bearer
  sources:
  - openapi/poweredbylight-com-openapi.yml
  - https://docs.light.dev/authentication
  token: AccountToken
  type: http
slug: poweredbylight-com-authentication
source_filename: poweredbylight-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.light.dev/authentication\ndocs: https://docs.light.dev/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: ServerTokenAuth\n  type: http\n  scheme: bearer\n  token: AppToken\n  applies_to: /v1/app/*\n  lifetime: long-lived, generated per App in the Light dashboard\n  description: AppTokens are used for privileged APIs such as creating new Accounts for your App, editing sensitive account details and generating AccountTokens.\n    Keep them server-side.\n  sources:\n  - openapi/poweredbylight-com-openapi.yml\n  - https://docs.light.dev/authentication\n- name: AccountTokenAuth\n  type: http\n  scheme: bearer\n  token: AccountToken\n  applies_to: /v1/account/*\n  lifetime: AccountTokens are not long-lived and will expire after 60 minutes (or at the expires_at timestamp returned)\n  issued_by: apps_api_app_account_create_account_token (POST /v1/app/accounts/{account_uuid}/token)\n  description: Per-account\
  \ token generated with the AppToken, safe to hand to a frontend client that refreshes it periodically.\n  sources:\n  - openapi/poweredbylight-com-openapi.yml\n  - https://docs.light.dev/authentication\nheader: 'Authorization: Bearer <token>'\noauth2: false\n"
source_yaml_url: https://artifacts.apis.io/poweredbylight-com/authentication/poweredbylight-com-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Energy
- Electricity
- Embedded Finance
- Virtual Power Plants
- Utilities
- White Label
- Clean Energy
---
