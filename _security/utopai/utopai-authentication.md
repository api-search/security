---
anonymous_access: false
api_key_in: []
api_specs:
- filename: utopai-public-api-openapi.yml
  format: yaml
  label: Utopai Studios Public API
  slug: utopai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utopai/openapi/utopai-public-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Utopai Studios Authentication
name_suffix: Authentication
oauth_flows: []
overview: Utopai Studios declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Utopai Studios
provider_slug: utopai
scheme_count: 1
schemes:
- applies_to: all endpoints
  env_var: PAI_KEY
  evidence: '"All media calls use the PAI media API envelope: Authorization: Bearer PAI_<key>"'
  format: 'Authorization: Bearer PAI_<key>'
  header: Authorization
  key_prefix: PAI_
  name: PAI API key (bearer)
  obtain: Create and manage API keys on the PAI Pro Developer Platform (https://pai-pro.utopaistudios.com/keys); the account must be topped up with credits first.
  scheme: bearer
  type: http
slug: utopai-authentication
source_filename: utopai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/Utopai-Research/pai-code/blob/main/docs/api_service.md\ndocs: https://github.com/Utopai-Research/pai-code/blob/main/docs/api_service.md\nname: Utopai PAI Pro authentication\nnote: The provider OpenAPI (openapi/utopai-openapi.yml) declares no securitySchemes; the scheme below is read from the API service docs and the spec info.description.\nschemes:\n- name: PAI API key (bearer)\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer PAI_<key>'\n  key_prefix: PAI_\n  env_var: PAI_KEY\n  obtain: Create and manage API keys on the PAI Pro Developer Platform (https://pai-pro.utopaistudios.com/keys); the account must be topped up with credits first.\n  evidence: '\"All media calls use the PAI media API envelope: Authorization: Bearer PAI_<key>\"'\n  applies_to: all endpoints\n"
source_yaml_url: https://artifacts.apis.io/utopai/authentication/utopai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Film
- Television
- Video Generation
- Media Production
- Entertainment
---
