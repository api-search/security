---
anonymous_access: false
api_key_in: []
api_specs:
- filename: outerport-openapi-generated.yml
  format: yaml
  label: Outerport API
  slug: outerport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outerport/openapi/_ae-authored/outerport-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Outerport Authentication
name_suffix: Authentication
oauth_flows: []
overview: Outerport declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Outerport
provider_slug: outerport
scheme_count: 1
schemes:
- description: All API endpoints require authentication using Bearer tokens. Include your API key in the Authorization header.
  format: 'Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  in: header
  name: bearerAuth
  scheme: bearer
  source: https://docs.outerport.com/api-reference/introduction
  type: http
slug: outerport-authentication
source_filename: outerport-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Outerport authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://docs.outerport.com/api-reference/introduction\ndocs: https://docs.outerport.com/api-reference/introduction\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_API_KEY'\n  description: All API endpoints require authentication using Bearer tokens. Include your API key in the Authorization header.\n  source: https://docs.outerport.com/api-reference/introduction\nkey_issuance:\n  self_serve: false\n  note: 'The docs state \"Contact your administrator to obtain an API key\" and \"Currently, the Outerport API is invite only. To get access, please contact us at support@outerport.com.\"'\n  source: https://docs.outerport.com/en/quickstart\nsdk_auth:\n- client: OuterportClient(api_key=\"your_api_key\")\n  source: https://docs.outerport.com/en/quickstart\n- cli: outerport login --url https://api.outerport.com\
  \ --key <your API key>\n  env_vars: [OUTERPORT_API_URL, OUTERPORT_API_KEY]\n  source: https://pypi.org/project/outerport/\n"
source_yaml_url: https://artifacts.apis.io/outerport/authentication/outerport-authentication.yml
summary_line: 1 scheme
tags:
- Virtual Commissioning
- Industrial Systems
- Electrical Design
- Engineering Tools
- Document Processing
- Artificial Intelligence
- Heavy Industry
---
