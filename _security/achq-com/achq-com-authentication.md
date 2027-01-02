---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: achq-com-onboarding-api-openapi.yml
  format: yaml
  label: ACHQ Onboarding API
  slug: achq-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/achq-com/openapi/achq-com-onboarding-api-openapi.yml
- filename: achq-com-platform-api-api-openapi.yml
  format: yaml
  label: ACHQ Platform API
  slug: achq-com-platform-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/achq-com/openapi/achq-com-platform-api-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: ACHQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: ACHQ secures its APIs with apiKey and http across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ACHQ
provider_slug: achq-com
scheme_count: 5
schemes:
- name: sec0
  scheme: basic
  sources:
  - openapi/achq-com-platform-api-openapi.yml
  type: http
- description: ProviderID needed to access the endpoints.
  in: header
  name: ProviderID
  parameter: ProviderID
  sources:
  - openapi/achq-com-speedchexonboarding-api-openapi.yml
  type: apiKey
- description: Provider_GateID needed to access the endpoints.
  in: header
  name: Provider_GateID
  parameter: Provider_GateID
  sources:
  - openapi/achq-com-speedchexonboarding-api-openapi.yml
  type: apiKey
- description: Provider_GateKey needed to access the endpoints.
  in: header
  name: Provider_GateKey
  parameter: Provider_GateKey
  sources:
  - openapi/achq-com-speedchexonboarding-api-openapi.yml
  type: apiKey
- api: ACHQ Applications API
  description: Send your API key in the Authorization header as a Bearer token on every request. Live keys start with achq_live_ and create real applications. Test keys start with achq_test_ and create practice records only.
  name: ApplicationsBearer
  scheme: bearer
  sources:
  - https://achq.com/developers/applications-api
  type: http
slug: achq-com-authentication
source_filename: achq-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource:\n- https://developers.achq.com/docs/authentication\n- https://developers.achq.com/docs/general-implementation-rules\n- https://achq.com/developers/applications-api\n- openapi/achq-com-platform-api-openapi.yml\n- openapi/achq-com-speedchexonboarding-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: sec0\n  type: http\n  scheme: basic\n  sources:\n  - openapi/achq-com-platform-api-openapi.yml\n- name: ProviderID\n  type: apiKey\n  in: header\n  parameter: ProviderID\n  description: ProviderID needed to access the endpoints.\n  sources:\n  - openapi/achq-com-speedchexonboarding-api-openapi.yml\n- name: Provider_GateID\n  type: apiKey\n  in: header\n  parameter: Provider_GateID\n  description: Provider_GateID needed to access the endpoints.\n  sources:\n  - openapi/achq-com-speedchexonboarding-api-openapi.yml\n- name: Provider_GateKey\n  type: apiKey\n  in: header\n  parameter:\
  \ Provider_GateKey\n  description: Provider_GateKey needed to access the endpoints.\n  sources:\n  - openapi/achq-com-speedchexonboarding-api-openapi.yml\n- name: ApplicationsBearer\n  type: http\n  scheme: bearer\n  api: ACHQ Applications API\n  description: Send your API key in the Authorization header as a Bearer token on every request. Live keys start with achq_live_ and create real applications. Test keys start with achq_test_ and create\n    practice records only.\n  sources:\n  - https://achq.com/developers/applications-api\ndocs: https://developers.achq.com/docs/authentication\nnotes:\n- 'Payments API: every Solution Provider is assigned a unique Provider ID, GateID, and GateKey required as part of each data packet sent to the ACHQ Gateway, plus merchant MerchantID / Merchant_GateID /\n  Merchant_GateKey; an IP filtering scheme may be implemented. Credentials are obtained from an ACHQ representative.'\n- Applications API keys are issued to approved referral and ISO partners by\
  \ emailing sales@achq.com and arrive as a one-time link.\nonboarding:\n  self_service: false\n  how: Please contact your ACHQ representative to obtain platform API credentials and enable IP whitelisting\n"
source_yaml_url: https://artifacts.apis.io/achq-com/authentication/achq-com-authentication.yml
summary_line: apiKey/http · 5 schemes
tags:
- ACH
- Payments
- eCheck
- Payment Gateway
- Bank Account Verification
- Tokenization
- Embedded Payments
- Merchant Onboarding
- Fintech
---
