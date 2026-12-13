---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stewai-com-openapi-generated.yml
  format: yaml
  label: StewAI API
  slug: stewai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stewai-com/openapi/_ae-authored/stewai-com-openapi-generated.yml
auth_types: []
description: Authentication methods for StewAI
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: StewAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: StewAI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: StewAI
provider_slug: stewai-com
scheme_count: 2
schemes:
- evidence: You sign in to StewAI through OAuth; no API key or manual credential setup is required.
  how_to_obtain: OAuth sign‑in flow as described in the connector documentation.
  name: StewAI OAuth
  scopes:
  - marketplace:read
  - recipes:read
  - marketplace:run
  - runs:read
  - recipes:author
  - recipes:test
  - recipes:publish
  type: oauth2
- evidence: 'Send the key as Bearer auth:'
  header: Authorization
  how_to_obtain: Generate an API key in the StewAI dashboard and provide it via the Authorization header.
  location: header
  name: StewAI API Key
  type: http-bearer
slug: stewai-com-authentication
source_filename: stewai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.stewai.com/mcp/oauth.md
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.stewai.com/mcp/oauth.md\nsources:\n- https://docs.stewai.com/mcp/oauth.md\n- https://docs.stewai.com/sdk-api/authentication.md\n- https://docs.stewai.com/using-stewai/tokens-and-references.md\n- https://docs.stewai.com/quickstart.md\ndescription: Authentication methods for StewAI\nschemes:\n- type: oauth2\n  name: StewAI OAuth\n  evidence: You sign in to StewAI through OAuth; no API key or manual credential setup is required.\n  scopes:\n  - marketplace:read\n  - recipes:read\n  - marketplace:run\n  - runs:read\n  - recipes:author\n  - recipes:test\n  - recipes:publish\n  how_to_obtain: OAuth sign‑in flow as described in the connector documentation.\n- type: http-bearer\n  name: StewAI API Key\n  evidence: 'Send the key as Bearer auth:'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in the StewAI dashboard and provide it via the Authorization\
  \ header.\ndocs: https://docs.stewai.com/mcp/oauth.md\n"
source_yaml_url: https://artifacts.apis.io/stewai-com/authentication/stewai-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Automation
- Workflows
- Marketplace
- Visual
---
