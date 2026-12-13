---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rankbrain-app-openapi-generated.yml
  format: yaml
  label: RankBrain AI API
  slug: rankbrain-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankbrain-app/openapi/_ae-authored/rankbrain-app-openapi-generated.yml
auth_types: []
description: Authentication for RankBrain AI MCP servers uses a Bearer token passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RankBrain AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: RankBrain AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RankBrain AI
provider_slug: rankbrain-app
scheme_count: 1
schemes:
- evidence: 'The entry runs npx -y mcp-remote https://rankbrain.app/api/mcp --header "Authorization: Bearer YOUR_KEY".'
  header: Authorization
  how_to_obtain: From the RankBrain AI dashboard when you sign up and receive your API key.
  location: header
  name: Bearer
  type: http-bearer
slug: rankbrain-app-authentication
source_filename: rankbrain-app-authentication.yml
source_heading: Authentication Profile
source_url: https://rankbrain.app/blog/seo-mcp-setup
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rankbrain.app/blog/seo-mcp-setup\nsources:\n- https://rankbrain.app/blog/seo-mcp-setup\ndescription: Authentication for RankBrain AI MCP servers uses a Bearer token passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'The entry runs npx -y mcp-remote https://rankbrain.app/api/mcp --header \"Authorization: Bearer YOUR_KEY\".'\n  location: header\n  header: Authorization\n  how_to_obtain: From the RankBrain AI dashboard when you sign up and receive your API key.\nnote: No OAuth2, API key query, or other authentication methods are documented on the page.\ndocs: https://rankbrain.app/blog/seo-mcp-setup\n"
source_yaml_url: https://artifacts.apis.io/rankbrain-app/authentication/rankbrain-app-authentication.yml
summary_line: 1 scheme
tags:
- SEO
- Artificial Intelligence
- Marketing
- Software-as-a-Service
- Automation
---
