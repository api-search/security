---
anonymous_access: false
api_key_in: []
api_specs:
- filename: uselamina-ai-openapi-generated.yml
  format: yaml
  label: Lamina API
  slug: uselamina-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uselamina-ai/openapi/_ae-authored/uselamina-ai-openapi-generated.yml
auth_types: []
description: Authentication schemes for Lamina
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Lamina Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lamina declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Lamina
provider_slug: uselamina-ai
scheme_count: 2
schemes:
- evidence: 'All endpoints use a workspace-scoped API key. x-api-key : lma_your_api_key'
  header: x-api-key
  how_to_obtain: Generate a workspace‑scoped API key in the Lamina console.
  location: header
  name: x-api-key
  type: apiKey
- evidence: MCP connections use OAuth instead — see MCP OAuth Install.
  how_to_obtain: Refer to the MCP OAuth installation guide for obtaining credentials.
  name: MCP OAuth
  type: oauth2
slug: uselamina-ai-authentication
source_filename: uselamina-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.uselamina.ai/introduction
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.uselamina.ai/introduction\nsources:\n- https://docs.uselamina.ai/introduction\ndescription: Authentication schemes for Lamina\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'All endpoints use a workspace-scoped API key. x-api-key : lma_your_api_key'\n  location: header\n  header: x-api-key\n  how_to_obtain: Generate a workspace‑scoped API key in the Lamina console.\n- type: oauth2\n  name: MCP OAuth\n  evidence: MCP connections use OAuth instead — see MCP OAuth Install.\n  how_to_obtain: Refer to the MCP OAuth installation guide for obtaining credentials.\ndocs: https://docs.uselamina.ai/introduction\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/uselamina-ai/authentication/uselamina-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Creative
- Marketing
- E-Commerce
- Automation
- Company
---
