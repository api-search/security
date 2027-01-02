---
anonymous_access: false
api_key_in: []
api_specs:
- filename: getrush-ai-api-openapi.json
  format: json
  label: Rush API API
  slug: rush-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrush-ai/openapi/_original/getrush-ai-api-openapi.json
auth_types: []
description: Clients authenticate by sending a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rush Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rush declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rush
provider_slug: getrush-ai
scheme_count: 1
schemes:
- evidence: 'curl "https://api.phoenix.so/o/$RUSH_ORG/api-keys" \  -H "Authorization: Bearer $RUSH_TOKEN"'
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
slug: getrush-ai-authentication
source_filename: getrush-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://getrush.ai/docs/api/list-api-keys.md
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://getrush.ai/docs/api/list-api-keys.md\nsources:\n- https://getrush.ai/docs/api/list-api-keys.md\n- https://getrush.ai/docs/api/create-api-key.md\n- https://getrush.ai/docs/api/update-api-key-webhook.md\n- https://getrush.ai/docs/api/revoke-api-key.md\ndescription: Clients authenticate by sending a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'curl \"https://api.phoenix.so/o/$RUSH_ORG/api-keys\" \\  -H \"Authorization: Bearer $RUSH_TOKEN\"'\n  location: header\n  header: Authorization\ndocs: https://getrush.ai/docs/api/list-api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/getrush-ai/authentication/getrush-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Platform
- Agents
- Automation
- Cloud
---
