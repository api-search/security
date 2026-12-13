---
anonymous_access: false
api_key_in: []
api_specs:
- filename: whenisbins-com-addresses-api-openapi.yml
  format: yaml
  label: WhenIsBins Addresses API
  slug: whenisbins-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-addresses-api-openapi.yml
- filename: whenisbins-com-calendar-url-api-openapi.yml
  format: yaml
  label: WhenIsBins Calendar Url API
  slug: whenisbins-com-calendar-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-calendar-url-api-openapi.yml
- filename: whenisbins-com-councils-api-openapi.yml
  format: yaml
  label: WhenIsBins Councils API
  slug: whenisbins-com-councils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-councils-api-openapi.yml
- filename: whenisbins-com-lookups-api-openapi.yml
  format: yaml
  label: WhenIsBins Lookups API
  slug: whenisbins-com-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-lookups-api-openapi.yml
- filename: whenisbins-com-schedules-api-openapi.yml
  format: yaml
  label: WhenIsBins Schedules API
  slug: whenisbins-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-schedules-api-openapi.yml
- filename: whenisbins-com-waste-types-api-openapi.yml
  format: yaml
  label: WhenIsBins Waste Types API
  slug: whenisbins-com-waste-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-waste-types-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WhenIsBins Authentication
name_suffix: Authentication
oauth_flows: []
overview: WhenIsBins secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WhenIsBins
provider_slug: whenisbins-com
scheme_count: 1
schemes:
- description: 'Free opaque token issued by the service operator. Request one by

    emailing hello@whenisbins.com. Send it only in the Authorization

    header, store it like a password, and do not embed it in public browser

    JavaScript. Tokens are individually revocable and use their own

    allowance, while outer network and global capacity limits still apply.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/whenisbins-com-openapi.yaml
  type: http
slug: whenisbins-com-authentication
source_filename: whenisbins-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/whenisbins-com-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: |-\n    Free opaque token issued by the service operator. Request one by\n    emailing hello@whenisbins.com. Send it only in the Authorization\n    header, store it like a password, and do not embed it in public browser\n    JavaScript. Tokens are individually revocable and use their own\n    allowance, while outer network and global capacity limits still apply.\n  sources:\n  - openapi/whenisbins-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/whenisbins-com/authentication/whenisbins-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Bin Collection
- United Kingdom
- Waste
---
