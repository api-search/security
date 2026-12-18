---
anonymous_access: false
api_key_in: []
api_specs:
- filename: happenstance-chat-api-openapi.yml
  format: yaml
  label: Happenstance Chat API
  slug: happenstance-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-chat-api-openapi.yml
- filename: happenstance-groups-api-openapi.yml
  format: yaml
  label: Happenstance Groups API
  slug: happenstance-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-groups-api-openapi.yml
- filename: happenstance-health-api-openapi.yml
  format: yaml
  label: Happenstance Health API
  slug: happenstance-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-health-api-openapi.yml
- filename: happenstance-livez-api-openapi.yml
  format: yaml
  label: Happenstance Livez API
  slug: happenstance-livez-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-livez-api-openapi.yml
- filename: happenstance-research-api-openapi.yml
  format: yaml
  label: Happenstance Research API
  slug: happenstance-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-research-api-openapi.yml
- filename: happenstance-search-api-openapi.yml
  format: yaml
  label: Happenstance Search API
  slug: happenstance-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-search-api-openapi.yml
- filename: happenstance-usage-api-openapi.yml
  format: yaml
  label: Happenstance Usage API
  slug: happenstance-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-usage-api-openapi.yml
- filename: happenstance-users-api-openapi.yml
  format: yaml
  label: Happenstance Users API
  slug: happenstance-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-users-api-openapi.yml
- filename: happenstance-validate-key-api-openapi.yml
  format: yaml
  label: Happenstance Validate Key API
  slug: happenstance-validate-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-validate-key-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Happenstance Authentication
name_suffix: Authentication
oauth_flows: []
overview: Happenstance secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Happenstance
provider_slug: happenstance
scheme_count: 1
schemes:
- description: All requests require an API key passed in the Authorization header.
  format: 'Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  in: header
  key_management: API keys are created and managed from the Settings page (https://happenstance.ai/developer/keys).
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/happenstance-openapi.yml
  - https://developer.happenstance.ai/api-reference/introduction
  type: http
slug: happenstance-authentication
source_filename: happenstance-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://developer.happenstance.ai/api-reference/introduction\ndocs: https://developer.happenstance.ai/api-reference/introduction\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_API_KEY'\n  description: All requests require an API key passed in the Authorization header.\n  key_management: API keys are created and managed from the Settings page (https://happenstance.ai/developer/keys).\n  sources:\n  - openapi/happenstance-openapi.yml\n  - https://developer.happenstance.ai/api-reference/introduction\nnote: No OAuth flows or scopes are documented for the REST API; the CLI also accepts the key via HPN_API_KEY or --api-key.\n"
source_yaml_url: https://artifacts.apis.io/happenstance/authentication/happenstance-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- People Search
- Artificial Intelligence
- Networking
- Warm Introductions
- Sales
- Recruiting
- MCP
- Y Combinator
---
