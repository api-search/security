---
anonymous_access: false
api_key_in: []
api_specs:
- filename: withhopper-com-openapi-generated.yml
  format: yaml
  label: Hopper API
  slug: hopper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhopper-com/openapi/_ae-authored/withhopper-com-openapi-generated.yml
auth_types: []
description: Hopper authenticates API requests using a bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hopper Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hopper declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hopper
provider_slug: withhopper-com
scheme_count: 1
schemes:
- evidence: 'authentication uses `Authorization: Bearer <HOPPER_API_KEY>`.'
  header: Authorization
  how_to_obtain: Create a key at withhopper.com/console/keys.
  location: header
  name: Bearer
  type: http-bearer
slug: withhopper-com-authentication
source_filename: withhopper-com-authentication.yml
source_heading: Authentication Profile
source_url: https://withhopper.com/skills.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://withhopper.com/skills.md\nsources:\n- https://withhopper.com/skills.md\n- https://docs.withhopper.com\n- https://docs.withhopper.com/\ndescription: Hopper authenticates API requests using a bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'authentication uses `Authorization: Bearer <HOPPER_API_KEY>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key at withhopper.com/console/keys.\ndocs: https://withhopper.com/skills.md\n"
source_yaml_url: https://artifacts.apis.io/withhopper-com/authentication/withhopper-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Inference
- Voice
- Speech-to-Text
- Text-to-Speech
- LLM
- Voice Agents
- MCP
---
