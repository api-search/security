---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: huodouai-com-a2a-api-openapi.yml
  format: yaml
  label: Huodouai Hub A2A标准 API
  slug: huodouai-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huodouai-com/openapi/huodouai-com-a2a-api-openapi.yml
- filename: huodouai-com-api-api-openapi.yml
  format: yaml
  label: Huodouai Hub 中枢真值API API
  slug: huodouai-com-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huodouai-com/openapi/huodouai-com-api-api-openapi.yml
- filename: huodouai-com-default-api-openapi.yml
  format: yaml
  label: Huodouai Hub 审核管理 API
  slug: huodouai-com-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huodouai-com/openapi/huodouai-com-default-api-openapi.yml
- filename: huodouai-com-oauth-oidc-api-openapi.yml
  format: yaml
  label: Huodouai Hub O Auth/OIDC API
  slug: huodouai-com-oauth-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huodouai-com/openapi/huodouai-com-oauth-oidc-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: derived
name: Huodouai Hub Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Huodouai Hub secures its APIs with apiKey and oauth2 across 5 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Huodouai Hub
provider_slug: huodouai-com
scheme_count: 5
schemes:
- in: header
  name: ExternalNode
  parameter: X-External-Node
  sources:
  - openapi/huodouai-com-openapi.yml
  type: apiKey
- in: header
  name: ExternalKey
  parameter: X-External-Key
  sources:
  - openapi/huodouai-com-openapi.yml
  type: apiKey
- in: header
  name: HomologousToken
  parameter: X-ZR-Token
  sources:
  - openapi/huodouai-com-openapi.yml
  type: apiKey
- in: header
  name: DIDAuth
  parameter: X-DID
  sources:
  - openapi/huodouai-com-openapi.yml
  type: apiKey
- flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: /v1/oauth/token
  name: OAuth2
  sources:
  - openapi/huodouai-com-openapi.yml
  type: oauth2
slug: huodouai-com-authentication
source_filename: huodouai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: derived\nsource: openapi/huodouai-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: ExternalNode\n  type: apiKey\n  in: header\n  parameter: X-External-Node\n  sources:\n  - openapi/huodouai-com-openapi.yml\n- name: ExternalKey\n  type: apiKey\n  in: header\n  parameter: X-External-Key\n  sources:\n  - openapi/huodouai-com-openapi.yml\n- name: HomologousToken\n  type: apiKey\n  in: header\n  parameter: X-ZR-Token\n  sources:\n  - openapi/huodouai-com-openapi.yml\n- name: DIDAuth\n  type: apiKey\n  in: header\n  parameter: X-DID\n  sources:\n  - openapi/huodouai-com-openapi.yml\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: /v1/oauth/token\n    scopes: 0\n  sources:\n  - openapi/huodouai-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/huodouai-com/authentication/huodouai-com-authentication.yml
summary_line: apiKey/oauth2 · 5 schemes
tags:
- AIOS
- MCP
- Compute
---
