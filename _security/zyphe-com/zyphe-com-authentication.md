---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: zyphe-com-flows-api-openapi.yml
  format: yaml
  label: Zyphe Flows API
  slug: zyphe-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-flows-api-openapi.yml
- filename: zyphe-com-sdk-aml-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: AML API'
  slug: zyphe-com-sdk-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-aml-api-openapi.yml
- filename: zyphe-com-sdk-external-alerts-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: External alerts API'
  slug: zyphe-com-sdk-external-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-external-alerts-api-openapi.yml
- filename: zyphe-com-sdk-kyb-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: KYB API'
  slug: zyphe-com-sdk-kyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-kyb-api-openapi.yml
- filename: zyphe-com-sdk-organizations-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: Organizations API'
  slug: zyphe-com-sdk-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-organizations-api-openapi.yml
- filename: zyphe-com-sdk-tin-check-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: TIN Check API'
  slug: zyphe-com-sdk-tin-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-tin-check-api-openapi.yml
- filename: zyphe-com-sdk-verification-requests-api-openapi.yml
  format: yaml
  label: 'Zyphe SDK: Verification Requests API'
  slug: zyphe-com-sdk-verification-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-sdk-verification-requests-api-openapi.yml
- filename: zyphe-com-transaction-monitoring-api-openapi.yml
  format: yaml
  label: Zyphe Transaction Monitoring API
  slug: zyphe-com-transaction-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-transaction-monitoring-api-openapi.yml
- filename: zyphe-com-verification-requests-api-openapi.yml
  format: yaml
  label: Zyphe Verification Requests API
  slug: zyphe-com-verification-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyphe-com/openapi/zyphe-com-verification-requests-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Zyphe Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zyphe secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Zyphe
provider_slug: zyphe-com
scheme_count: 2
schemes:
- description: Set the token string including the 'Bearer ' prefix.
  in: header
  name: jwt-auth
  parameter: authorization
  sources:
  - openapi/zyphe-com-openapi.json
  type: apiKey
- description: Set your API key in the x-api-key header.
  in: header
  name: x-api-key
  parameter: x-api-key
  sources:
  - openapi/zyphe-com-openapi.json
  type: apiKey
slug: zyphe-com-authentication
source_filename: zyphe-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zyphe-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: jwt-auth\n  type: apiKey\n  in: header\n  parameter: authorization\n  description: Set the token string including the 'Bearer ' prefix.\n  sources:\n  - openapi/zyphe-com-openapi.json\n- name: x-api-key\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Set your API key in the x-api-key header.\n  sources:\n  - openapi/zyphe-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/zyphe-com/authentication/zyphe-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Artificial Intelligence
- Compliance
- KYC
- KYB
- AML
---
