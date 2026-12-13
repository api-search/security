---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Adri AI MCP clients as documented.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Adri AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Adri AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Adri AI
provider_slug: adri-ai
scheme_count: 1
schemes:
- evidence: 'Use this HTTP header format: Authorization: Bearer <your_access_token>'
  header: Authorization
  how_to_obtain: Create a personal access token in Project Settings → Access Tokens, then copy the generated token.
  location: header
  name: Bearer token
  type: http-bearer
slug: adri-ai-authentication
source_filename: adri-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.getadri.ai/adri-mcp-server/authenticate-using-token/
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.getadri.ai/adri-mcp-server/authenticate-using-token/\nsources:\n- https://docs.getadri.ai/adri-mcp-server/authenticate-using-token/\n- https://docs.getadri.ai/adri-mcp-server/agent-booster-setup/\n- https://docs.getadri.ai/adri-mcp-server/setup-enabler-framework/\n- https://docs.getadri.ai/adri-mcp-server/setup-img-extraction/\ndescription: Authentication methods for Adri AI MCP clients as documented.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Use this HTTP header format: Authorization: Bearer <your_access_token>'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a personal access token in Project Settings → Access Tokens, then copy the generated token.\ndocs: https://docs.getadri.ai/adri-mcp-server/authenticate-using-token/\n"
source_yaml_url: https://artifacts.apis.io/adri-ai/authentication/adri-ai-authentication.yml
summary_line: 1 scheme
tags:
- SAP Development
- AI Agents
- ERP Migration
- ABAP
- S/4HANA
---
