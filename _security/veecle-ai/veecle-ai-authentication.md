---
anonymous_access: false
api_key_in: []
api_specs:
- filename: veecle-ai-openapi-generated.yml
  format: yaml
  label: Veecle API
  slug: veecle-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veecle-ai/openapi/_ae-authored/veecle-ai-openapi-generated.yml
auth_types: []
description: Authentication schemes for Veecle Chiplab API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Veecle Authentication
name_suffix: Authentication
oauth_flows: []
overview: Veecle declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Veecle
provider_slug: veecle-ai
scheme_count: 1
schemes:
- evidence: use it as a bearer token on the MCP server.
  header: Authorization
  how_to_obtain: Create one on the API Keys page, give it a name, and copy the value when Chiplab shows it.
  location: header
  name: Personal Access Token
  type: http-bearer
slug: veecle-ai-authentication
source_filename: veecle-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.veecle.ai/platform/api-keys.md
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.veecle.ai/platform/api-keys.md\nsources:\n- https://docs.veecle.ai/platform/api-keys.md\n- https://docs.veecle.ai/quickstart.md\ndescription: Authentication schemes for Veecle Chiplab API\nschemes:\n- type: http-bearer\n  name: Personal Access Token\n  evidence: use it as a bearer token on the MCP server.\n  location: header\n  header: Authorization\n  how_to_obtain: Create one on the API Keys page, give it a name, and copy the value when Chiplab shows it.\ndocs: https://docs.veecle.ai/platform/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/veecle-ai/authentication/veecle-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Hardware
- Integration
- Platform
---
