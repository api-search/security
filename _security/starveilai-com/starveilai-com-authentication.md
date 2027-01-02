---
anonymous_access: false
api_key_in: []
api_specs:
- filename: starveilai-com-openapi-generated.yml
  format: yaml
  label: StarVeil AI — Comic, Manga & Webtoon Studio API
  slug: starveilai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starveilai-com/openapi/_ae-authored/starveilai-com-openapi-generated.yml
auth_types:
- apiKey
- oauth2
description: Authentication methods for StarVeil AI include revocable API keys (sv_live_ keys) and an optional OAuth 2.1 flow for the HTTP MCP endpoint.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: StarVeil AI — Comic, Manga & Webtoon Studio Authentication
name_suffix: Authentication
oauth_flows: []
overview: StarVeil AI — Comic, Manga & Webtoon Studio secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: StarVeil AI — Comic, Manga & Webtoon Studio
provider_slug: starveilai-com
scheme_count: 2
schemes:
- evidence: On first run, the CLI automatically opens your browser for 1-click approval and saves a revocable sv_live_ key locally — zero config, zero restart.
  how_to_obtain: Run the StarVeil CLI; the first command opens a browser for approval and generates a revocable sv_live_ key saved locally.
  name: sv_live_ key
  type: apiKey
- evidence: For no-shell or MCP Apps UI hosts, connect directly to https://starveilai.com/api/mcp via OAuth 2.1.
  how_to_obtain: Use the OAuth 2.1 flow as described for the MCP endpoint; specific URLs and scopes are not listed on the page.
  name: OAuth 2.1 for MCP
  type: oauth2
slug: starveilai-com-authentication
source_filename: starveilai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://starveilai.com/agents
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://starveilai.com/agents\nsources:\n- https://starveilai.com/agents\ndescription: Authentication methods for StarVeil AI include revocable API keys (sv_live_ keys) and an optional OAuth 2.1 flow for the HTTP MCP\n  endpoint.\nschemes:\n- type: apiKey\n  name: sv_live_ key\n  evidence: On first run, the CLI automatically opens your browser for 1-click approval and saves a revocable sv_live_ key locally — zero config,\n    zero restart.\n  how_to_obtain: Run the StarVeil CLI; the first command opens a browser for approval and generates a revocable sv_live_ key saved locally.\n- type: oauth2\n  name: OAuth 2.1 for MCP\n  evidence: For no-shell or MCP Apps UI hosts, connect directly to https://starveilai.com/api/mcp via OAuth 2.1.\n  how_to_obtain: Use the OAuth 2.1 flow as described for the MCP endpoint; specific URLs and scopes are not listed on the page.\ndocs: https://starveilai.com/agents\n"
source_yaml_url: https://artifacts.apis.io/starveilai-com/authentication/starveilai-com-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Comic
- Webtoon
- AI storyboard
- Creator tools
- Pricing
- Cloud
- Open-source skills
---
