---
anonymous_access: false
api_key_in: []
api_specs:
- filename: openlegacy-openapi-generated.yml
  format: yaml
  label: OpenLegacy API
  slug: openlegacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlegacy/openapi/_ae-authored/openlegacy-openapi-generated.yml
auth_types: []
description: OpenLegacy authentication schemes
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OpenLegacy Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenLegacy declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OpenLegacy
provider_slug: openlegacy
scheme_count: 1
schemes:
- evidence: Configure CLI (`ol`), agent, MCP client, or generated service with `x-api-key` / `OL_HUB_API_KEY`
  header: x-api-key
  how_to_obtain: Generated in the Hub UI and shown once
  location: header
  name: API Key
  type: apiKey
slug: openlegacy-authentication
source_filename: openlegacy-authentication.yml
source_heading: Authentication Profile
source_url: https://www.openlegacy.com/features/platform-api-keys.md
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.openlegacy.com/features/platform-api-keys.md\nsources:\n- https://www.openlegacy.com/features/platform-api-keys.md\n- https://www.openlegacy.com/features/ol-gene-token-optimization-context-efficiency.md\n- https://www.openlegacy.com/faq/code-git-available-token-prompt\n- https://www.openlegacy.com/mcp-public\ndescription: OpenLegacy authentication schemes\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Configure CLI (`ol`), agent, MCP client, or generated service with `x-api-key` / `OL_HUB_API_KEY`\n  location: header\n  header: x-api-key\n  how_to_obtain: Generated in the Hub UI and shown once\ndocs: https://www.openlegacy.com/features/platform-api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/openlegacy/authentication/openlegacy-authentication.yml
summary_line: 1 scheme
tags:
- Mainframe Modernization
- AI‑Ready Services
- Legacy Integration
- Enterprise Software
---
