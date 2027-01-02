---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dynamite-openapi-generated.yml
  format: yaml
  label: Dynamite API
  slug: dynamite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamite/openapi/_ae-authored/dynamite-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dynamite Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dynamite declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dynamite
provider_slug: dynamite
scheme_count: 1
schemes:
- evidence: Use the returned endpoint and key.
  header: Authorization
  how_to_obtain: Copy the key from the Dynamite MCP connection details and store it in your client’s secret store.
  location: header
  name: MCP Key
  type: http-bearer
slug: dynamite-authentication
source_filename: dynamite-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.usedynamite.com/start/quickstart.md
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.usedynamite.com/start/quickstart.md\nsources:\n- https://docs.usedynamite.com/start/quickstart.md\n- https://docs.usedynamite.com/agents/workflow.md\n- https://docs.usedynamite.com/internals/authoring.md\nschemes:\n- type: http-bearer\n  name: MCP Key\n  evidence: Use the returned endpoint and key.\n  location: header\n  header: Authorization\n  how_to_obtain: Copy the key from the Dynamite MCP connection details and store it in your client’s secret store.\ndocs: https://docs.usedynamite.com/start/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/dynamite/authentication/dynamite-authentication.yml
summary_line: 1 scheme
tags:
- Personalization
- Artificial Intelligence
- Websites
- Software-as-a-Service
- B2B
- Integration
---
