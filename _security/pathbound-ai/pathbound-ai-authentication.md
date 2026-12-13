---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pathbound-ai-openapi-generated.yml
  format: yaml
  label: Pathbound AI API
  slug: pathbound-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pathbound-ai/openapi/_ae-authored/pathbound-ai-openapi-generated.yml
auth_types: []
description: Authentication methods for Pathbound API and MCP server
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pathbound AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pathbound AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pathbound AI
provider_slug: pathbound-ai
scheme_count: 2
schemes:
- evidence: 'Pass the key in the `Authorization` header with the `Bearer` scheme:'
  header: Authorization
  how_to_obtain: Create a key in Settings → API keys in the Pathbound dashboard.
  location: header
  name: API Key
  type: http-bearer
- authorize_url: https://api.pathbound.ai/mcp/authorize
  evidence: 'The MCP server accepts two kinds of credentials: - **OAuth 2.0** with Pathbound''s native login — for interactive clients (Claude.ai) where a human can complete a browser flow.'
  flows:
  - authorization_code
  how_to_obtain: Interactive client initiates GET /authorize on the MCP server, which redirects to Pathbound login and returns a one‑time code that is exchanged for tokens via POST /mcp/token.
  name: MCP OAuth
  scopes:
  - contacts:read
  - contacts:write
  - companies:read
  - companies:write
  - deals:read
  - deals:write
  - events:read
  - streams:read
  - knowledge:read
  - knowledge:write
  - actions:write
  - enrichment:write
  - streams:write
  type: oauth2
slug: pathbound-ai-authentication
source_filename: pathbound-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://pathbound.ai/docs/getting-started/authentication.md
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pathbound.ai/docs/getting-started/authentication.md\nsources:\n- https://pathbound.ai/docs/getting-started/authentication.md\n- https://pathbound.ai/docs/mcp/authentication.md\n- https://pathbound.ai/docs/getting-started/authentication\n- https://pathbound.ai/docs/mcp/authentication\ndescription: Authentication methods for Pathbound API and MCP server\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Pass the key in the `Authorization` header with the `Bearer` scheme:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings → API keys in the Pathbound dashboard.\n- type: oauth2\n  name: MCP OAuth\n  evidence: 'The MCP server accepts two kinds of credentials: - **OAuth 2.0** with Pathbound''s native login — for interactive clients (Claude.ai)\n    where a human can complete a browser flow.'\n  flows:\n  - authorization_code\n  authorize_url:\
  \ https://api.pathbound.ai/mcp/authorize\n  scopes:\n  - contacts:read\n  - contacts:write\n  - companies:read\n  - companies:write\n  - deals:read\n  - deals:write\n  - events:read\n  - streams:read\n  - knowledge:read\n  - knowledge:write\n  - actions:write\n  - enrichment:write\n  - streams:write\n  how_to_obtain: Interactive client initiates GET /authorize on the MCP server, which redirects to Pathbound login and returns a one‑time code\n    that is exchanged for tokens via POST /mcp/token.\ndocs: https://pathbound.ai/docs/getting-started/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/pathbound-ai/authentication/pathbound-ai-authentication.yml
summary_line: 2 schemes
tags:
- Identity Resolution
- Customer Data Platform
- AI Integration
- CRM Integration
---
