---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Cloudlabels Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cloudlabels declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Cloudlabels
provider_slug: cloudlabels-io
scheme_count: 2
schemes:
- authorization_servers:
  - https://api.cloudlabels.io
  bearer_methods_supported:
  - header
  description: Your assistant signs in through OAuth in your browser on app.cloudlabels.io ... Your assistant opens an approval page on app.cloudlabels.io. Check the app name, redirect host and workspace, pick your permissions, and click Allow.
  discovery: https://api.cloudlabels.io/.well-known/oauth-protected-resource
  discovery_status: 200
  name: oauth2
  scopes: scopes/cloudlabels-io-scopes.yml
  type: oauth2
- description: a scoped API key created in Cloudlabels settings for servers and headless tools ... Keys expire after at most 365 days, or after 90 days without use.
  name: apiKey
  non_interactive: true
  type: apiKey
slug: cloudlabels-io-authentication
source_filename: cloudlabels-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.cloudlabels.io/mcp/\ndocs: https://www.cloudlabels.io/mcp/\nscope: Cloudlabels MCP server (https://api.cloudlabels.io/mcp). No REST API is published.\nschemes:\n- name: oauth2\n  type: oauth2\n  description: \"Your assistant signs in through OAuth in your browser on app.cloudlabels.io ... Your assistant opens an approval page on app.cloudlabels.io. Check the app name, redirect host and workspace, pick your permissions, and click Allow.\"\n  authorization_servers:\n  - https://api.cloudlabels.io\n  bearer_methods_supported:\n  - header\n  discovery: https://api.cloudlabels.io/.well-known/oauth-protected-resource\n  discovery_status: 200\n  scopes: scopes/cloudlabels-io-scopes.yml\n- name: apiKey\n  type: apiKey\n  description: \"a scoped API key created in Cloudlabels settings for servers and headless tools ... Keys expire after at most 365 days, or after 90 days without use.\"\n  non_interactive: true\nnotes:\n\
  - New OAuth connections and API keys are read-only by default; writing and printing are enabled explicitly by an owner or admin, and deletion requires a separate Allow deletion opt-in.\n- Tokens and API keys are stored only as hashes; access can be revoked per connection or for all connections in Cloudlabels settings.\n- The unauthenticated MCP endpoint returns 401 (pre-flight probe, 2026-12-24).\n"
source_yaml_url: https://artifacts.apis.io/cloudlabels-io/authentication/cloudlabels-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Labels
- Barcodes
- Label Printing
- QR Codes
- Inventory
- MCP
- Model Context Protocol
---
