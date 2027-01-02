---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kismetai-io-openapi-generated.yml
  format: yaml
  label: Kismet for Unreal Engine API
  slug: kismetai-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kismetai-io/openapi/_ae-authored/kismetai-io-openapi-generated.yml
auth_types: []
description: Authentication methods documented for Kismet for Unreal Engine.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kismet for Unreal Engine Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kismet for Unreal Engine declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Kismet for Unreal Engine
provider_slug: kismetai-io
scheme_count: 1
schemes:
- evidence: 'Authentication: a bearer token stored in the .kismet folder of your home directory.'
  header: Authorization
  how_to_obtain: The token is created the first time the MCP endpoint receives a request; call the endpoint (e.g., via curl) and read the file ~/.kismet/mcp_token.
  location: header
  name: Authorization
  type: http-bearer
slug: kismetai-io-authentication
source_filename: kismetai-io-authentication.yml
source_heading: Authentication Profile
source_url: https://kismetai.io/docs/api-keys
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://kismetai.io/docs/api-keys\nsources:\n- https://kismetai.io/docs/api-keys\n- https://kismetai.io/docs/troubleshooting\n- https://kismetai.io/guides/unreal-engine-mcp-server\ndescription: Authentication methods documented for Kismet for Unreal Engine.\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Authentication: a bearer token stored in the .kismet folder of your home directory.'\n  location: header\n  header: Authorization\n  how_to_obtain: The token is created the first time the MCP endpoint receives a request; call the endpoint (e.g., via curl) and read the file\n    ~/.kismet/mcp_token.\nnote: No other authentication schemes (apiKey, oauth2, etc.) are described on the provided pages.\ndocs: https://kismetai.io/docs/api-keys\n"
source_yaml_url: https://artifacts.apis.io/kismetai-io/authentication/kismetai-io-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Unreal Engine
- Open Source
- Plugins
- Developer Tools
---
