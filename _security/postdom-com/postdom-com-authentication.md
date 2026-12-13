---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Postdom MCP API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Postdom Authentication
name_suffix: Authentication
oauth_flows: []
overview: Postdom declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Postdom
provider_slug: postdom-com
scheme_count: 2
schemes:
- evidence: 'Clients that support MCP OAuth sign in to Postdom; any client can instead send a workspace key as "Authorization: Bearer <key>".'
  header: Authorization
  how_to_obtain: OAuth 2.1 with dynamic client registration (metadata at https://api.postdom.com/.well-known/oauth-protected-resource)
  location: header
  name: OAuth 2.1
  type: oauth2
- evidence: 'Clients that support MCP OAuth sign in to Postdom; any client can instead send a workspace key as "Authorization: Bearer <key>".'
  header: Authorization
  how_to_obtain: Workspace key created in Postdom under Connected apps → For developers
  location: header
  name: Workspace key
  type: http-bearer
slug: postdom-com-authentication
source_filename: postdom-com-authentication.yml
source_heading: Authentication Profile
source_url: https://postdom.com/docs/availability
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://postdom.com/docs/availability\nsources:\n- https://postdom.com/docs/availability\n- https://postdom.com/docs/tools/get-workspace-status\n- https://postdom.com/docs/agents/quickstart\n- https://postdom.com/docs/agents/quickstart.md\ndescription: Authentication methods for Postdom MCP API\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: 'Clients that support MCP OAuth sign in to Postdom; any client can instead send a workspace key as \"Authorization: Bearer <key>\".'\n  location: header\n  header: Authorization\n  how_to_obtain: OAuth 2.1 with dynamic client registration (metadata at https://api.postdom.com/.well-known/oauth-protected-resource)\n- type: http-bearer\n  name: Workspace key\n  evidence: 'Clients that support MCP OAuth sign in to Postdom; any client can instead send a workspace key as \"Authorization: Bearer <key>\".'\n  location: header\n  header: Authorization\n\
  \  how_to_obtain: Workspace key created in Postdom under Connected apps → For developers\ndocs: https://postdom.com/docs/availability\n"
source_yaml_url: https://artifacts.apis.io/postdom-com/authentication/postdom-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Social Media
- Video Generation
- Marketing
- Automation
---
