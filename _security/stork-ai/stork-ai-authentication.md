---
anonymous_access: true
api_key_in: []
api_specs:
- filename: stork-ai-live-avatars-api-openapi.yml
  format: yaml
  label: Stork.AI Live Avatars API
  slug: stork-ai-live-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-live-avatars-api-openapi.yml
- filename: stork-ai-singing-video-api-openapi.yml
  format: yaml
  label: Stork.AI Singing Video API
  slug: stork-ai-singing-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-singing-video-api-openapi.yml
- filename: stork-ai-speech-api-openapi.yml
  format: yaml
  label: Stork.AI Speech API
  slug: stork-ai-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-speech-api-openapi.yml
- filename: stork-ai-talking-photo-api-openapi.yml
  format: yaml
  label: Stork.AI Talking Photo API
  slug: stork-ai-talking-photo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-talking-photo-api-openapi.yml
- filename: stork-ai-uploads-api-openapi.yml
  format: yaml
  label: Stork.AI Uploads API
  slug: stork-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-uploads-api-openapi.yml
- filename: stork-ai-voices-api-openapi.yml
  format: yaml
  label: Stork.AI Voices API
  slug: stork-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-voices-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Stork.AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stork.AI secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Stork.AI
provider_slug: stork-ai
scheme_count: 3
schemes:
- applies_to:
  - Stork API (https://api.stork.ai/api/v1)
  - Stork MCP Server paid route (https://mcp.stork.ai/mcp, https://mcp.stork.ai/core)
  description: sk_stork_... key from stork.ai/dashboard/settings
  header: 'Authorization: Bearer sk_stork_...'
  key_prefix: sk_stork_
  name: bearer
  note: One key and one credit balance cover every API (developers.md). GET /voices needs no key.
  obtain: https://www.stork.ai/dashboard/api
  scheme: bearer
  sources:
  - openapi/stork-ai-openapi.yml
  - https://www.stork.ai/developers.md
  type: http
- description: For MCP clients that cannot send a key (e.g. Claude on the web), add https://mcp.stork.ai/pro; the app opens Stork, you sign in and allow it, and calls are charged to your Stork balance.
  flows:
    authorizationCode:
      authorizationUrl: https://www.stork.ai/dashboard/connect
      grant_types:
      - authorization_code
      - refresh_token
      pkce: S256
      registrationUrl: https://mcp.stork.ai/oauth/register
      scopes:
        mcp: Access to the Stork MCP server
      tokenUrl: https://mcp.stork.ai/oauth/token
      token_endpoint_auth_methods:
      - none
  name: mcp-oauth
  protected_resource: https://mcp.stork.ai/pro
  sources:
  - https://api.stork.ai/.well-known/oauth-protected-resource
  - https://api.stork.ai/.well-known/oauth-authorization-server
  - https://www.stork.ai/mcp/docs
  type: oauth2
- description: The core (https://mcp.stork.ai/core) and directory (https://mcp.stork.ai/directory) MCP endpoints need no account and no key; free use is 150 calls a day per caller.
  name: none
  sources:
  - https://www.stork.ai/mcp/docs
  type: none
slug: stork-ai-authentication
source_filename: stork-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.stork.ai/developers.md\ndocs: https://www.stork.ai/developers.md\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: sk_stork_... key from stork.ai/dashboard/settings\n  key_prefix: sk_stork_\n  header: 'Authorization: Bearer sk_stork_...'\n  obtain: https://www.stork.ai/dashboard/api\n  applies_to:\n  - Stork API (https://api.stork.ai/api/v1)\n  - Stork MCP Server paid route (https://mcp.stork.ai/mcp, https://mcp.stork.ai/core)\n  note: One key and one credit balance cover every API (developers.md). GET /voices needs no key.\n  sources:\n  - openapi/stork-ai-openapi.yml\n  - https://www.stork.ai/developers.md\n- name: mcp-oauth\n  type: oauth2\n  description: For MCP clients that cannot send a key (e.g. Claude on the web), add https://mcp.stork.ai/pro; the\n    app opens Stork, you sign in and allow it, and calls are charged to your Stork balance.\n\
  \  flows:\n    authorizationCode:\n      authorizationUrl: https://www.stork.ai/dashboard/connect\n      tokenUrl: https://mcp.stork.ai/oauth/token\n      registrationUrl: https://mcp.stork.ai/oauth/register\n      pkce: S256\n      token_endpoint_auth_methods: [none]\n      grant_types: [authorization_code, refresh_token]\n      scopes:\n        mcp: Access to the Stork MCP server\n  protected_resource: https://mcp.stork.ai/pro\n  sources:\n  - https://api.stork.ai/.well-known/oauth-protected-resource\n  - https://api.stork.ai/.well-known/oauth-authorization-server\n  - https://www.stork.ai/mcp/docs\n- name: none\n  type: none\n  description: The core (https://mcp.stork.ai/core) and directory (https://mcp.stork.ai/directory) MCP endpoints need\n    no account and no key; free use is 150 calls a day per caller.\n  sources:\n  - https://www.stork.ai/mcp/docs\n"
source_yaml_url: https://artifacts.apis.io/stork-ai/authentication/stork-ai-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- Video Generation
- Text-to-Speech
- Talking Avatars
- MCP
- Web Search
- Developer Tools
---
