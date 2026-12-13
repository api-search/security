---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sagots-com-operations-api-openapi.yml
  format: yaml
  label: SAGOT Operations API
  slug: sagots-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagots-com/openapi/sagots-com-operations-api-openapi.yml
auth_types: []
description: SAGOT authenticates requests using an API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SAGOT Authentication
name_suffix: Authentication
oauth_flows: []
overview: SAGOT declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SAGOT
provider_slug: sagots-com
scheme_count: 1
schemes:
- evidence: 'Call SAGOT operations over HTTPS: authenticate with an API key, ...'
  header: Authorization
  how_to_obtain: Create an API key under Settings → API keys and keep it in an environment variable (e.g., SAGOT_TOKEN).
  location: header
  name: API key
  type: http-bearer
slug: sagots-com-authentication
source_filename: sagots-com-authentication.yml
source_heading: Authentication Profile
source_url: https://sagots.com/docs/api-quickstart.md
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sagots.com/docs/api-quickstart.md\nsources:\n- https://sagots.com/docs/api-quickstart.md\n- https://sagots.com/docs/mcp-quickstart.md\n- https://sagots.com/docs/mcp-quickstart\n- https://sagots.com/docs/api-quickstart\ndescription: SAGOT authenticates requests using an API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'Call SAGOT operations over HTTPS: authenticate with an API key, ...'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key under Settings → API keys and keep it in an environment variable (e.g., SAGOT_TOKEN).\ndocs: https://sagots.com/docs/api-quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/sagots-com/authentication/sagots-com-authentication.yml
summary_line: 1 scheme
tags:
- Voice Agents
- Automation
- Conversational AI
- Business Tools
- Software-as-a-Service
---
