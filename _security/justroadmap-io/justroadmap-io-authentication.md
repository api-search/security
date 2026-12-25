---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: JustRoadmap Authentication
name_suffix: Authentication
oauth_flows: []
overview: JustRoadmap declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: JustRoadmap
provider_slug: justroadmap-io
scheme_count: 3
schemes:
- applies_to: REST API v1 (https://www.justroadmap.io/api/v1)
  bearerFormat: JWT
  description: 'Send the Clerk session JWT on every call except /meta. "Bearer header only. Cookies are ignored." Session tokens are short-lived (about 60s); call getToken() right before each request. Missing, malformed, expired, tampered or other-instance tokens return 401 UNAUTHENTICATED with WWW-Authenticate: Bearer.'
  name: clerkSessionBearer
  scheme: bearer
  type: http
- applies_to: MCP server (https://www.justroadmap.io/mcp)
  authorization_servers:
  - https://www.justroadmap.io
  description: '"Your assistant opens a JustRoadmap sign-in page (OAuth 2.1 with PKCE)." The user then grants each workspace no access, read only, or read and change.'
  discovery: https://www.justroadmap.io/.well-known/oauth-protected-resource
  flow: authorizationCode
  name: mcpOAuth
  pkce: true
  scopes:
  - roadmaps:read
  - roadmaps:write
  type: oauth2
- applies_to: MCP server
  description: '"For clients without OAuth, create a personal access token in Connected assistants and send it as Authorization: Bearer <token>."'
  name: mcpPersonalAccessToken
  scheme: bearer
  type: http
slug: justroadmap-io-authentication
source_filename: justroadmap-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.justroadmap.io/developers/api\n- https://www.justroadmap.io/developers\n- https://www.justroadmap.io/.well-known/oauth-protected-resource\ndocs: https://www.justroadmap.io/developers/api\nschemes:\n- name: clerkSessionBearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  applies_to: REST API v1 (https://www.justroadmap.io/api/v1)\n  description: 'Send the Clerk session JWT on every call except /meta. \"Bearer header only. Cookies are ignored.\" Session\n    tokens are short-lived (about 60s); call getToken() right before each request. Missing, malformed, expired, tampered or\n    other-instance tokens return 401 UNAUTHENTICATED with WWW-Authenticate: Bearer.'\n- name: mcpOAuth\n  type: oauth2\n  flow: authorizationCode\n  pkce: true\n  applies_to: MCP server (https://www.justroadmap.io/mcp)\n  description: '\"Your assistant opens a JustRoadmap sign-in page (OAuth 2.1 with PKCE).\" The user then grants\
  \ each workspace\n    no access, read only, or read and change.'\n  authorization_servers:\n  - https://www.justroadmap.io\n  scopes:\n  - roadmaps:read\n  - roadmaps:write\n  discovery: https://www.justroadmap.io/.well-known/oauth-protected-resource\n- name: mcpPersonalAccessToken\n  type: http\n  scheme: bearer\n  applies_to: MCP server\n  description: '\"For clients without OAuth, create a personal access token in Connected assistants and send it as Authorization:\n    Bearer <token>.\"'\nunauthenticated_endpoints:\n- GET /api/v1/meta\n- GET /api/status\n"
source_yaml_url: https://artifacts.apis.io/justroadmap-io/authentication/justroadmap-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Roadmaps
- Product Management
- Project Planning
- Timelines
- MCP
- Productivity
---
