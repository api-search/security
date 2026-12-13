---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: naver-clova-api-openapi.yml
  format: yaml
  label: Naver Clova API
  slug: naver-clova-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-clova-api-openapi.yml
- filename: naver-maps-api-openapi.yml
  format: yaml
  label: Naver Maps API
  slug: naver-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-maps-api-openapi.yml
- filename: naver-naver-login-api-openapi.yml
  format: yaml
  label: Naver Naver Login API
  slug: naver-naver-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-naver-login-api-openapi.yml
- filename: naver-naver-services-api-openapi.yml
  format: yaml
  label: Naver Naver Services API
  slug: naver-naver-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-naver-services-api-openapi.yml
- filename: naver-papago-api-openapi.yml
  format: yaml
  label: Naver Papago API
  slug: naver-papago-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naver/openapi/naver-papago-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Naver Authentication
name_suffix: Authentication
oauth_flows: []
overview: Naver secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Naver
provider_slug: naver
scheme_count: 3
schemes:
- description: 네이버 로그인을 거치는 API호출시 필요합니다.
  in: header
  name: accessToken
  parameter: token
  sources:
  - openapi/naver-openapi.yml
  type: apiKey
- description: 애플리케이션 등록시 발급되는 ClientID값입니다.
  in: header
  name: clientId
  parameter: X-Naver-Client-Id
  sources:
  - openapi/naver-openapi.yml
  type: apiKey
- description: 애플리케이션 등록시 발급되는 ClientSecret값입니다.
  in: header
  name: clientSecret
  parameter: X-Naver-Client-Secret
  sources:
  - openapi/naver-openapi.yml
  type: apiKey
slug: naver-authentication
source_filename: naver-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/naver-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: accessToken\n  type: apiKey\n  in: header\n  parameter: token\n  description: 네이버 로그인을 거치는 API호출시 필요합니다.\n  sources:\n  - openapi/naver-openapi.yml\n- name: clientId\n  type: apiKey\n  in: header\n  parameter: X-Naver-Client-Id\n  description: 애플리케이션 등록시 발급되는 ClientID값입니다.\n  sources:\n  - openapi/naver-openapi.yml\n- name: clientSecret\n  type: apiKey\n  in: header\n  parameter: X-Naver-Client-Secret\n  description: 애플리케이션 등록시 발급되는 ClientSecret값입니다.\n  sources:\n  - openapi/naver-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/naver/authentication/naver-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Search
- Translation
- Maps
- Cloud Platform
- Artificial Intelligence
- South Korea
- OAuth
- SMS
- OCR
- Webtoon
- Authentication
---
