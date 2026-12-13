---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Yokka agents is performed with workspace tokens.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Yokka Authentication
name_suffix: Authentication
oauth_flows: []
overview: Yokka declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Yokka
provider_slug: yokka-ai
scheme_count: 2
schemes:
- evidence: Agents authenticate with a workspace token . Create and revoke tokens in workspace settings.
  header: Authorization
  how_to_obtain: Create and revoke tokens in workspace settings.
  location: header
  name: Workspace token
  type: http-bearer
- evidence: Each token also has a private link ( /mcp/c/<token> ) so clients that can’t set headers can still connect.
  how_to_obtain: Create and revoke tokens in workspace settings.
  location: url
  name: Workspace token private link
  token_url: /mcp/c/<token>
  type: other
slug: yokka-ai-authentication
source_filename: yokka-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://yokka.ai/docs/concepts/agents/
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://yokka.ai/docs/concepts/agents/\nsources:\n- https://yokka.ai/docs/concepts/agents/\n- https://yokka.ai/docs/teams/tokens/\n- https://yokka.ai/docs/concepts/agents\n- https://yokka.ai/docs/teams/tokens\ndescription: Authentication for Yokka agents is performed with workspace tokens.\nschemes:\n- type: http-bearer\n  name: Workspace token\n  evidence: Agents authenticate with a workspace token . Create and revoke tokens in workspace settings.\n  location: header\n  header: Authorization\n  how_to_obtain: Create and revoke tokens in workspace settings.\n- type: other\n  name: Workspace token private link\n  evidence: Each token also has a private link ( /mcp/c/<token> ) so clients that can’t set headers can still connect.\n  location: url\n  token_url: /mcp/c/<token>\n  how_to_obtain: Create and revoke tokens in workspace settings.\ndocs: https://yokka.ai/docs/concepts/agents/\n"
source_yaml_url: https://artifacts.apis.io/yokka-ai/authentication/yokka-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Kanban
- Collaboration
- Development
---
