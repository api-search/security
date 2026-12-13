---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bindjs_openapi.json
  format: json
  label: Metabind API
  slug: metabind-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metabind-ai/openapi/bindjs_openapi.json
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: metabind-ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: metabind-ai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: metabind-ai
provider_slug: metabind-ai
scheme_count: 1
schemes:
- evidence: '-H "Authorization: Bearer YOUR_JWT"'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
slug: metabind-ai-authentication
source_filename: metabind-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.metabind.ai/rest/api-keys/create
source_yaml: "generated: '2026-10-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.metabind.ai/rest/api-keys/create\nsources:\n- https://docs.metabind.ai/rest/api-keys/create\n- https://docs.metabind.ai/rest/api-keys/delete\n- https://docs.metabind.ai/rest/api-keys/get\n- https://docs.metabind.ai/rest/api-keys/list\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '-H \"Authorization: Bearer YOUR_JWT\"'\n  location: header\n  header: Authorization\ndocs: https://docs.metabind.ai/rest/api-keys/create\n"
source_yaml_url: https://artifacts.apis.io/metabind-ai/authentication/metabind-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Platform
- UI
- Agents
- Interactive
- Component Kit
---
