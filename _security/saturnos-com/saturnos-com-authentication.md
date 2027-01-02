---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: saturnos-com-accounts-api-openapi.yml
  format: yaml
  label: Saturn Accounts API
  slug: saturnos-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-accounts-api-openapi.yml
- filename: saturnos-com-contacts-api-openapi.yml
  format: yaml
  label: Saturn Contacts API
  slug: saturnos-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-contacts-api-openapi.yml
- filename: saturnos-com-employees-api-openapi.yml
  format: yaml
  label: Saturn Employees API
  slug: saturnos-com-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-employees-api-openapi.yml
- filename: saturnos-com-meetingnotes-api-openapi.yml
  format: yaml
  label: Saturn Meeting Notes API
  slug: saturnos-com-meetingnotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-meetingnotes-api-openapi.yml
- filename: saturnos-com-webhooks-api-openapi.yml
  format: yaml
  label: Saturn Webhooks API
  slug: saturnos-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Saturn Authentication
name_suffix: Authentication
oauth_flows: []
overview: Saturn secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Saturn
provider_slug: saturnos-com
scheme_count: 1
schemes:
- errors:
    '401': Missing, invalid, revoked or expired API key
    '403': Your key lacks the scope for this operation
  format: 'Authorization: Api-Key <your key>'
  in: header
  issuance: Issued by Saturn; keys are shown once at creation and cannot be recovered.
  name: apiKeyAuth
  parameter: Authorization
  rotation: If a key is lost or exposed, ask Saturn to revoke it and issue a new one.
  scope: firm (the key identifies the firm; no organisation parameter)
  sources:
  - openapi/saturnos-com-openapi.yml
  type: apiKey
slug: saturnos-com-authentication
source_filename: saturnos-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://developer.saturnos.com/partner.md\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  sources:\n  - openapi/saturnos-com-openapi.yml\n  format: 'Authorization: Api-Key <your key>'\n  scope: firm (the key identifies the firm; no organisation parameter)\n  issuance: Issued by Saturn; keys are shown once at creation and cannot be recovered.\n  rotation: If a key is lost or exposed, ask Saturn to revoke it and issue a new one.\n  errors:\n    '401': Missing, invalid, revoked or expired API key\n    '403': Your key lacks the scope for this operation\ndocs: https://developer.saturnos.com/partner\nscopes_note: Docs state keys carry per-operation scope (403 when a key lacks it) but\n  publish no scope list.\n"
source_yaml_url: https://artifacts.apis.io/saturnos-com/authentication/saturnos-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Financial Advice
- Wealth Management
- Artificial Intelligence
- Meeting Notes
- Fintech
- CRM
- United Kingdom
---
