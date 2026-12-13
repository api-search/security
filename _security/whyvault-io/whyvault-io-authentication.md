---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for WhyVault MCP server
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ohrlaf GmbH Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ohrlaf GmbH declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ohrlaf GmbH
provider_slug: whyvault-io
scheme_count: 2
schemes:
- evidence: 'Sign-in: OAuth 2.1 with authorization code and PKCE (S256)'
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Dynamic Client Registration (RFC 7591) and OAuth 2.1 authorization code flow with PKCE
  location: header
  name: OAuth 2.1
  type: http-bearer
- evidence: 'Without OAuth: clients send an access key from Connect agents as Authorization: Bearer wv_…'
  header: Authorization
  how_to_obtain: Create an access key under Connect agents in the WhyVault UI
  location: header
  name: Access key
  type: http-bearer
slug: whyvault-io-authentication
source_filename: whyvault-io-authentication.yml
source_heading: Authentication Profile
source_url: https://whyvault.io/docs/agents/other
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://whyvault.io/docs/agents/other\nsources:\n- https://whyvault.io/docs/agents/other\n- https://whyvault.io/docs/quickstart.md\n- https://whyvault.io/guides/obsidian.md\n- https://whyvault.io/docs/quickstart\ndescription: Authentication methods for WhyVault MCP server\nschemes:\n- type: http-bearer\n  name: OAuth 2.1\n  evidence: 'Sign-in: OAuth 2.1 with authorization code and PKCE (S256)'\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  how_to_obtain: Dynamic Client Registration (RFC 7591) and OAuth 2.1 authorization code flow with PKCE\n- type: http-bearer\n  name: Access key\n  evidence: 'Without OAuth: clients send an access key from Connect agents as Authorization: Bearer wv_…'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an access key under Connect agents in the WhyVault UI\ndocs: https://whyvault.io/docs/agents/other\n"
source_yaml_url: https://artifacts.apis.io/whyvault-io/authentication/whyvault-io-authentication.yml
summary_line: 2 schemes
tags:
- AI Assistant
- Shared Memory
- Markdown notes
- Version History
---
