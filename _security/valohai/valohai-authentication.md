---
anonymous_access: false
api_key_in: []
api_specs:
- filename: valohai-openapi-generated.yml
  format: yaml
  label: Valohai REST API
  slug: valohai-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valohai/openapi/_ae-authored/valohai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Valohai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Valohai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Valohai
provider_slug: valohai
scheme_count: 1
schemes:
- description: Personal API token generated under My Profile -> Authentication -> Manage Tokens -> Generate New Token. "This token grants full access to your Valohai account." Shown only once; generating one requires a login within the last 5 minutes.
  env_var_convention: VH_API_TOKEN
  format: 'Authorization: Token <token>'
  id: apiKey
  in: header
  name: Authorization
  scoped: false
  type: apiKey
slug: valohai-authentication
source_filename: valohai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Valohai authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.valohai.com/automation-overview/rest-api/getting-started.md\ndocs: https://docs.valohai.com/automation-overview/rest-api/getting-started.md\nschemes:\n- id: apiKey\n  type: apiKey\n  in: header\n  name: Authorization\n  format: 'Authorization: Token <token>'\n  description: Personal API token generated under My Profile -> Authentication -> Manage Tokens -> Generate New Token. \"This token grants full access to your Valohai account.\" Shown only once; generating one requires a login within the last 5 minutes.\n  env_var_convention: VH_API_TOKEN\n  scoped: false\noauth2: false\nnotes:\n- Self-hosted installations use their own domain (https://youraddress/api/v0/).\n- Since 2026-12-11 unauthenticated requests receive 401 Unauthorized instead of 403 Forbidden (changelog).\n"
source_yaml_url: https://artifacts.apis.io/valohai/authentication/valohai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MLOps
- Machine Learning
- Artificial Intelligence
- LLM
- Model Training
- Pipelines
- Data Versioning
---
