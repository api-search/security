---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for SEO Perception MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SEO Perception Authentication
name_suffix: Authentication
oauth_flows: []
overview: SEO Perception declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SEO Perception
provider_slug: seoperception-com
scheme_count: 2
schemes:
- evidence: 'Prefer OAuth Connect in Cursor or Claude when the client offers it: you sign in in the browser, approve access, and the client receives tokens without pasting a secret into a config file.'
  name: OAuth
  type: oauth2
- evidence: Personal access tokens are for clients that need a Bearer secret in the environment (for example SEOPERCEPTION_MCP_TOKEN ).
  header: Authorization
  how_to_obtain: Create and revoke MCP personal access tokens in Account → MCP; the token secret is shown once and stored as SEOPERCEPTION_MCP_TOKEN.
  name: Personal Access Token
  type: http-bearer
slug: seoperception-com-authentication
source_filename: seoperception-com-authentication.yml
source_heading: Authentication Profile
source_url: https://seoperception.com/docs/mcp-for-cursor
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://seoperception.com/docs/mcp-for-cursor\nsources:\n- https://seoperception.com/docs/mcp-for-cursor\n- https://seoperception.com/docs/dashboard-getting-started\n- https://seoperception.com/docs/favicon-setup\ndescription: Authentication methods for SEO Perception MCP\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: 'Prefer OAuth Connect in Cursor or Claude when the client offers it: you sign in in the browser, approve access, and the client receives\n    tokens without pasting a secret into a config file.'\n- type: http-bearer\n  name: Personal Access Token\n  evidence: Personal access tokens are for clients that need a Bearer secret in the environment (for example SEOPERCEPTION_MCP_TOKEN ).\n  header: Authorization\n  how_to_obtain: Create and revoke MCP personal access tokens in Account → MCP; the token secret is shown once and stored as SEOPERCEPTION_MCP_TOKEN.\ndocs:\
  \ https://seoperception.com/docs/mcp-for-cursor\n"
source_yaml_url: https://artifacts.apis.io/seoperception-com/authentication/seoperception-com-authentication.yml
summary_line: 2 schemes
tags:
- SEO
- Artificial Intelligence
- Marketing
- Analytics
- Automation
---
