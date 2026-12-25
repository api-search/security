---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: DevShelf.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: DevShelf.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DevShelf.io
provider_slug: devshelf-io
scheme_count: 1
schemes:
- applies_to: https://devshelf.io/mcp
  evidence: DevShelf.io runs a read-only remote MCP server. No account, no API key.
  name: none
  note: For Claude custom connectors the docs say to "choose No sign-in". Site accounts ("Sign in", My Shelf) exist for the website only and were not probed.
  type: none
slug: devshelf-io-authentication
source_filename: devshelf-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://devshelf.io/agents\ndocs: https://devshelf.io/agents\nname: DevShelf.io authentication\nsummary: The only programmatic surface, the remote MCP server at https://devshelf.io/mcp, is documented as read-only with no authentication. No REST API or API keys are published.\nschemes:\n- name: none\n  type: none\n  applies_to: https://devshelf.io/mcp\n  evidence: \"DevShelf.io runs a read-only remote MCP server. No account, no API key.\"\n  note: For Claude custom connectors the docs say to \"choose No sign-in\". Site accounts (\"Sign in\", My Shelf) exist for the website only and were not probed.\nobserved:\n  - url: https://devshelf.io/mcp\n    probe: MCP initialize (JSON-RPC POST, documented endpoint) from a non-browser client\n    status: 403\n    body: Cross-site POST form submissions are forbidden\n    note: The 403 is a cross-site/origin check at the web framework edge, not an authentication challenge; the pre-flight\
  \ dossier recorded the endpoint answering text/event-stream.\n"
source_yaml_url: https://artifacts.apis.io/devshelf-io/authentication/devshelf-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Developer Tools
- Directory
- Catalog
- MCP
- AI Agents
- Developer Resources
---
