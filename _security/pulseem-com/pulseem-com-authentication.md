---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pulseem-com-accountsapi-api-openapi.yml
  format: yaml
  label: Pulseem Accounts API
  slug: pulseem-com-accountsapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulseem-com/openapi/pulseem-com-accountsapi-api-openapi.yml
- filename: pulseem-com-clientstatusapi-api-openapi.yml
  format: yaml
  label: Pulseem Client Status API
  slug: pulseem-com-clientstatusapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulseem-com/openapi/pulseem-com-clientstatusapi-api-openapi.yml
- filename: pulseem-com-emailapi-api-openapi.yml
  format: yaml
  label: Pulseem Email API
  slug: pulseem-com-emailapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulseem-com/openapi/pulseem-com-emailapi-api-openapi.yml
- filename: pulseem-com-smsapi-api-openapi.yml
  format: yaml
  label: Pulseem Sms API
  slug: pulseem-com-smsapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulseem-com/openapi/pulseem-com-smsapi-api-openapi.yml
- filename: pulseem-com-whatsappapi-api-openapi.yml
  format: yaml
  label: Pulseem Whatsapp API
  slug: pulseem-com-whatsappapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulseem-com/openapi/pulseem-com-whatsappapi-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Pulseem Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pulseem secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pulseem
provider_slug: pulseem-com
scheme_count: 1
schemes:
- description: 'Api key needed to access the endpoints. X-Api-Key: My_API_Key'
  in: header
  name: APIKey
  parameter: APIKey
  sources:
  - openapi/pulseem-com-openapi.json
  type: apiKey
slug: pulseem-com-authentication
source_filename: pulseem-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/pulseem-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKey\n  type: apiKey\n  in: header\n  parameter: APIKey\n  description: 'Api key needed to access the endpoints. X-Api-Key: My_API_Key'\n  sources:\n  - openapi/pulseem-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pulseem-com/authentication/pulseem-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Marketing
- Communications
- Software-as-a-Service
- Email
- SMS
---
