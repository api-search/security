---
anonymous_access: false
api_key_in: []
api_specs:
- filename: willog-box-openapi-generated.yml
  format: yaml
  label: Willog box API
  slug: box-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willog/openapi/_ae-authored/willog-box-openapi-generated.yml
- filename: willog-core-openapi-generated.yml
  format: yaml
  label: Willog core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willog/openapi/_ae-authored/willog-core-openapi-generated.yml
- filename: willog-ocean-openapi-generated.yml
  format: yaml
  label: Willog ocean API
  slug: ocean-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willog/openapi/_ae-authored/willog-ocean-openapi-generated.yml
- filename: willog-vehicle-openapi-generated.yml
  format: yaml
  label: Willog vehicle API
  slug: vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/willog/openapi/_ae-authored/willog-vehicle-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Willog Authentication
name_suffix: Authentication
oauth_flows: []
overview: Willog declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Willog
provider_slug: willog
scheme_count: 2
schemes:
- description: 'API Key Authentication: "Include the provided API key in the request header." Header format { "Authorization" : "Bearer <api-key>" }. "All API requests must include the API key issued by our company."'
  name: apiKeyBearer
  scheme: bearer
  type: http
- description: 'AccessToken Authentication: "After successful authentication, you will receive an AccessToken." Header format { "Authorization" : "Bearer <AccessToken>" }. "Please note that the AccessToken is time-limited and will expire." The docs do not publish how the AccessToken is obtained (no token endpoint is documented).'
  name: accessTokenBearer
  scheme: bearer
  type: http
slug: willog-authentication
source_filename: willog-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Willog authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.willog.io/docs/api-usage-guide-md\ndocs: https://docs.willog.io/docs/api-usage-guide-md\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  description: 'API Key Authentication: \"Include the provided API key in the request header.\" Header format { \"Authorization\" : \"Bearer <api-key>\" }. \"All API requests must include the API key issued by our company.\"'\n- name: accessTokenBearer\n  type: http\n  scheme: bearer\n  description: 'AccessToken Authentication: \"After successful authentication, you will receive an AccessToken.\" Header format { \"Authorization\" : \"Bearer <AccessToken>\" }. \"Please note that the AccessToken is time-limited and will expire.\" The docs do not publish how the AccessToken is obtained (no token endpoint is documented).'\nnotes:\n- 'Two services share https://openapi.willog.io: /ext/* and /hub/*. \"Endpoints 1 and 2 are different services\
  \ and may have different authentication methods. Please use the authentication method as instructed by your account representative.\"'\n- Credentials are issued by Willog to partner accounts; there is no self-service key signup documented.\n- 'Authentication failure returns HTTP 400 with { \"code\" : \"A0010\" } (not 401).'\n"
source_yaml_url: https://artifacts.apis.io/willog/authentication/willog-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Logistics
- Supply Chain
- IoT
- Cold Chain
- Insurance
- Monitoring
- South Korea
---
