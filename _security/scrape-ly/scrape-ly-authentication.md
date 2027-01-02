---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scrape-ly-openapi-generated.yml
  format: yaml
  label: Scrape.ly API
  slug: scrape-ly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrape-ly/openapi/_ae-authored/scrape-ly-openapi-generated.yml
auth_types: []
description: Authentication methods for Scrape.ly APIs and MCP server
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Scrape.ly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scrape.ly declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Scrape.ly
provider_slug: scrape-ly
scheme_count: 1
schemes:
- evidence: 'Every key is sent the same way, in the `Authorization` header:'
  header: Authorization
  how_to_obtain: Create an API key in Settings → API & Integrations and use it as a Bearer token.
  location: header
  name: API token
  type: http-bearer
slug: scrape-ly-authentication
source_filename: scrape-ly-authentication.yml
source_heading: Authentication Profile
source_url: https://scrape.ly/blog/reddit-mcp.md
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://scrape.ly/blog/reddit-mcp.md\nsources:\n- https://scrape.ly/blog/reddit-mcp.md\n- https://scrape.ly/blog/scrape-youtube-comments.md\n- https://scrape.ly/docs/api-keys.md\n- https://scrape.ly/docs/cli-auth.md\ndescription: Authentication methods for Scrape.ly APIs and MCP server\nschemes:\n- type: http-bearer\n  name: API token\n  evidence: 'Every key is sent the same way, in the `Authorization` header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → API & Integrations and use it as a Bearer token.\ndocs: https://scrape.ly/blog/reddit-mcp.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/scrape-ly/authentication/scrape-ly-authentication.yml
summary_line: 1 scheme
tags:
- Web Scraping
- Data Extraction
- Developer Platform
- API Integration
- Marketplace
- Automation
---
