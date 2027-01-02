---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ranktide-io-openapi-generated.yml
  format: yaml
  label: Ranktide API
  slug: ranktide-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ranktide-io/openapi/_ae-authored/ranktide-io-openapi-generated.yml
auth_types: []
description: Authentication methods for Ranktide MCP server
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ranktide Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ranktide declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ranktide
provider_slug: ranktide-io
scheme_count: 2
schemes:
- evidence: 'Any other client that supports custom HTTP headers can send Authorization: Bearer YOUR_API_KEY or x-api-key: YOUR_API_KEY .'
  header: Authorization
  how_to_obtain: Create a key in the app Settings → API keys and copy it.
  location: header
  name: API Key (Bearer)
  type: apiKey
- evidence: 'Any other client that supports custom HTTP headers can send Authorization: Bearer YOUR_API_KEY or x-api-key: YOUR_API_KEY .'
  header: x-api-key
  how_to_obtain: Create a key in the app Settings → API keys and copy it.
  location: header
  name: API Key (x-api-key)
  type: apiKey
slug: ranktide-io-authentication
source_filename: ranktide-io-authentication.yml
source_heading: Authentication Profile
source_url: https://ranktide.io/docs/mcp
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ranktide.io/docs/mcp\nsources:\n- https://ranktide.io/docs/mcp\n- https://ranktide.io/docs/getting-started\n- https://ranktide.io/docs/agent-setup\n- https://ranktide.io/docs/skills/setup\ndescription: Authentication methods for Ranktide MCP server\nschemes:\n- type: apiKey\n  name: API Key (Bearer)\n  evidence: 'Any other client that supports custom HTTP headers can send Authorization: Bearer YOUR_API_KEY or x-api-key: YOUR_API_KEY .'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the app Settings → API keys and copy it.\n- type: apiKey\n  name: API Key (x-api-key)\n  evidence: 'Any other client that supports custom HTTP headers can send Authorization: Bearer YOUR_API_KEY or x-api-key: YOUR_API_KEY .'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a key in the app Settings → API keys and copy it.\ndocs: https://ranktide.io/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/ranktide-io/authentication/ranktide-io-authentication.yml
summary_line: 2 schemes
tags:
- SEO
- AI
- Marketing
- Analytics
- Ranktide
- Company
---
