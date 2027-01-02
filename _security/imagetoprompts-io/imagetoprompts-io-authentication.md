---
anonymous_access: false
api_key_in: []
api_specs:
- filename: imagetoprompts-io-openapi-generated.yml
  format: yaml
  label: ImageToPrompts REST API
  slug: imagetoprompts-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagetoprompts-io/openapi/_ae-authored/imagetoprompts-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ImageToPrompts Authentication
name_suffix: Authentication
oauth_flows: []
overview: ImageToPrompts declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ImageToPrompts
provider_slug: imagetoprompts-io
scheme_count: 1
schemes:
- applies_to:
  - REST API v1
  - MCP server https://imagetoprompts.io/api/mcp
  format: Bearer i2p_...
  header: Authorization
  name: bearer
  scheme: bearer
  sources:
  - openapi/_ae-authored/imagetoprompts-io-openapi-generated.yml
  - https://imagetoprompts.io/mcp
  type: http
slug: imagetoprompts-io-authentication
source_filename: imagetoprompts-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://imagetoprompts.io/mcp\ndocs: https://imagetoprompts.io/mcp\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: Bearer i2p_...\n  sources:\n  - openapi/_ae-authored/imagetoprompts-io-openapi-generated.yml\n  - https://imagetoprompts.io/mcp\n  applies_to:\n  - REST API v1\n  - MCP server https://imagetoprompts.io/api/mcp\ntoken_lifecycle:\n  issuance: Create an API token in your account settings (sign-in required).\n  max_active: 5\n  validity: 90 days\n  storage: Only SHA-256 hashes are stored on the server.\n  rotation: Rotating a token invalidates the previous secret immediately while preserving task ownership.\noauth: null\n"
source_yaml_url: https://artifacts.apis.io/imagetoprompts-io/authentication/imagetoprompts-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Image Generation
- Prompts
- Computer Vision
- MCP
- Generative AI
---
