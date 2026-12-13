---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vergio-ai-openapi-generated.yml
  format: yaml
  label: Vergio API
  slug: vergio-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vergio-ai/openapi/_ae-authored/vergio-ai-openapi-generated.yml
auth_types: []
description: Authentication methods published for Vergio
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vergio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vergio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vergio
provider_slug: vergio-ai
scheme_count: 1
schemes:
- evidence: Send it as a Bearer token.
  header: Authorization
  how_to_obtain: Create a key under Integrations > API & MCP; the full key is shown once and must be copied.
  location: header
  name: API key
  type: http-bearer
slug: vergio-ai-authentication
source_filename: vergio-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://vergio.ai/docs/workspace/api-keys.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vergio.ai/docs/workspace/api-keys.md\nsources:\n- https://vergio.ai/docs/workspace/api-keys.md\n- https://vergio.ai/blog/connect-claude-to-vergio-mcp.md\n- https://vergio.ai/docs/workspace/api-keys\n- https://vergio.ai/changelog/2026-07-09-connect-claude.md\ndescription: Authentication methods published for Vergio\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: Send it as a Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key under Integrations > API & MCP; the full key is shown once and must be copied.\nnote: OAuth‑based sign‑in for Claude is described, but no token or authorize URLs, flows, or scopes are published, so no OAuth scheme is listed.\ndocs: https://vergio.ai/docs/workspace/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/vergio-ai/authentication/vergio-ai-authentication.yml
summary_line: 1 scheme
tags:
- Shopify
- Growth Engine
- Marketing Automation
- B2B
- Software-as-a-Service
---
