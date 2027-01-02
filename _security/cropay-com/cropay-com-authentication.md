---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cropay-com-openapi-generated.yml
  format: yaml
  label: Cropay Payment API
  slug: cropay-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cropay-com/openapi/_ae-authored/cropay-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cropay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cropay declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cropay
provider_slug: cropay-com
scheme_count: 1
schemes:
- environments:
  - sandbox
  - production
  evidence: Manage and use merchant credentials server-side as specified in the approved integration guide.
  name: Merchant credentials
  note: The section is titled "Authentication & Request Signing". The mechanism is defined only in the integration guide supplied after merchant review.
  type: unspecified
  usage: server-side only
slug: cropay-com-authentication
source_filename: cropay-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://cropay.com/en/developers/\ndocs: https://cropay.com/en/developers/\nsummary: Merchant credentials used server-side, with request signing; separate sandbox and production secrets. The\n  credential type, header names and signing algorithm for API requests are not public.\nschemes:\n- name: Merchant credentials\n  type: unspecified\n  usage: server-side only\n  environments:\n  - sandbox\n  - production\n  evidence: Manage and use merchant credentials server-side as specified in the approved integration guide.\n  note: The section is titled \"Authentication & Request Signing\". The mechanism is defined only in the integration\n    guide supplied after merchant review.\n"
source_yaml_url: https://artifacts.apis.io/cropay-com/authentication/cropay-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Payments
- Fintech
- International
- Card Acquiring
- Payment Gateway
- 3D Secure
---
