---
anonymous_access: false
api_key_in: []
api_specs:
- filename: todowl-com-openapi-generated.yml
  format: yaml
  label: ToDowl API
  slug: todowl-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todowl-com/openapi/_ae-authored/todowl-com-openapi-generated.yml
auth_types: []
description: Authentication via API key
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ToDowl Authentication
name_suffix: Authentication
oauth_flows: []
overview: ToDowl declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ToDowl
provider_slug: todowl-com
scheme_count: 1
schemes:
- evidence: AI clients send it to the MCP server in an Authorization header, usually set up once in the client config.
  header: Authorization
  how_to_obtain: Create a personal key in Settings, then copy it once shown.
  location: header
  name: API key
  type: apiKey
slug: todowl-com-authentication
source_filename: todowl-com-authentication.yml
source_heading: Authentication Profile
source_url: https://help.todowl.com/articles/api-keys/
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.todowl.com/articles/api-keys/\nsources:\n- https://help.todowl.com/articles/api-keys/\n- https://help.todowl.com/ru/articles/api-keys/\ndescription: Authentication via API key\nschemes:\n- type: apiKey\n  name: API key\n  evidence: AI clients send it to the MCP server in an Authorization header, usually set up once in the client config.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a personal key in Settings, then copy it once shown.\ndocs: https://help.todowl.com/articles/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/todowl-com/authentication/todowl-com-authentication.yml
summary_line: 1 scheme
tags:
- Calendar
- Notes
- AI Assistant
- Integration
---
