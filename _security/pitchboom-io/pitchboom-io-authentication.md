---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: pitchboom Authentication
name_suffix: Authentication
oauth_flows: []
overview: pitchboom secures its APIs with oauth2 and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: pitchboom
provider_slug: pitchboom-io
scheme_count: 2
schemes:
- description: 'OAuth 2.1 sign-in for clients that support it (claude.ai and Claude Desktop custom connectors, ChatGPT, Claude Code, the MCP Inspector): add only https://pitchboom.io/api/mcp; the user approves the app on pitchboom and picks its permissions. Protected resource metadata at https://pitchboom.io/.well-known/oauth-protected-resource/api/mcp (CHANGELOG 1.1.0). Connected apps are listed and disconnected at https://pitchboom.io/settings/api.'
  name: oauth2
  protected_resource_metadata: https://pitchboom.io/.well-known/oauth-protected-resource/api/mcp
  type: oauth2
- description: 'Personal API key created at https://pitchboom.io/settings/api, sent as Authorization: Bearer <key>. Keys start with pb_live_; permissions are chosen at creation; revocable at any time. The server refuses a key passed in the URL. pitchboom stores only a hash. Requires the Pro, Premium or Cinema plan.'
  env_var: PITCHBOOM_API_KEY
  key_prefix: pb_live_
  name: personalApiKey
  scheme: bearer
  type: http
slug: pitchboom-io-authentication
source_filename: pitchboom-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://raw.githubusercontent.com/arseneHuot/pitchboom/main/README.md\ndocs: https://pitchboom.io/docs/mcp\nsummary:\n  types: [oauth2, http]\nschemes:\n- name: oauth2\n  type: oauth2\n  description: 'OAuth 2.1 sign-in for clients that support it (claude.ai and Claude Desktop custom connectors, ChatGPT,\n    Claude Code, the MCP Inspector): add only https://pitchboom.io/api/mcp; the user approves the app on pitchboom and picks\n    its permissions. Protected resource metadata at https://pitchboom.io/.well-known/oauth-protected-resource/api/mcp\n    (CHANGELOG 1.1.0). Connected apps are listed and disconnected at https://pitchboom.io/settings/api.'\n  protected_resource_metadata: https://pitchboom.io/.well-known/oauth-protected-resource/api/mcp\n- name: personalApiKey\n  type: http\n  scheme: bearer\n  description: 'Personal API key created at https://pitchboom.io/settings/api, sent as Authorization: Bearer <key>. Keys start\n\
  \    with pb_live_; permissions are chosen at creation; revocable at any time. The server refuses a key passed in the URL.\n    pitchboom stores only a hash. Requires the Pro, Premium or Cinema plan.'\n  key_prefix: pb_live_\n  env_var: PITCHBOOM_API_KEY\n"
source_yaml_url: https://artifacts.apis.io/pitchboom-io/authentication/pitchboom-io-authentication.yml
summary_line: oauth2/http · 2 schemes
tags:
- Company
- AI Video
- Video Generation
- Advertising
- Marketing
- Motion Graphics
- MCP
---
