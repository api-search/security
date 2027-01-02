---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: PocketCaddie Authentication
name_suffix: Authentication
oauth_flows: []
overview: PocketCaddie declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PocketCaddie
provider_slug: pocketcaddie-io
scheme_count: 2
schemes:
- applies_to:
  - search_drills
  - get_drill
  - practice_plan
  - diagnose_ball_flight
  - about_pocketcaddie
  evidence: https://pocketcaddie.io/ai ("add a custom MCP server with the URL below and no authentication")
  name: anonymous
  type: none
- applies_to:
  - recent_sessions
  - session_detail
  - progress
  - goals
  - rounds
  - coach_plan
  bearer_methods:
  - header
  evidence: https://pocketcaddie.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://pocketcaddie.io/oauth/authorize
      refreshUrl: https://pocketcaddie.io/oauth/token
      scopes:
        sessions:read: Read the linked golfer's range sessions (named in protected-resource metadata; no description published)
      tokenUrl: https://pocketcaddie.io/oauth/token
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://pocketcaddie.io/oauth/register
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: pocketcaddie-io-authentication
source_filename: pocketcaddie-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://pocketcaddie.io/.well-known/oauth-authorization-server ; https://pocketcaddie.io/.well-known/oauth-protected-resource\n  ; https://pocketcaddie.io/ai\nsummary: 'PocketCaddie publishes no REST API. Its agent surface is a remote MCP server at https://pocketcaddie.io/mcp:\n  drill-library tools are anonymous (\"no authentication\" per /ai), and golfer-account tools are protected by OAuth\n  2.0 authorization code with PKCE (S256), public clients (token_endpoint_auth_methods none), dynamic client registration\n  and client ID metadata documents, as advertised in RFC 8414 / RFC 9728 metadata.'\ndocs: https://pocketcaddie.io/ai\nschemes:\n- name: anonymous\n  type: none\n  applies_to:\n  - search_drills\n  - get_drill\n  - practice_plan\n  - diagnose_ball_flight\n  - about_pocketcaddie\n  evidence: https://pocketcaddie.io/ai (\"add a custom MCP server with the URL below and no authentication\")\n- name: oauth2\n  type: oauth2\n\
  \  flows:\n    authorizationCode:\n      authorizationUrl: https://pocketcaddie.io/oauth/authorize\n      tokenUrl: https://pocketcaddie.io/oauth/token\n      refreshUrl: https://pocketcaddie.io/oauth/token\n      scopes:\n        sessions:read: Read the linked golfer's range sessions (named in protected-resource metadata; no description\n          published)\n  pkce:\n  - S256\n  registration_endpoint: https://pocketcaddie.io/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  bearer_methods:\n  - header\n  applies_to:\n  - recent_sessions\n  - session_detail\n  - progress\n  - goals\n  - rounds\n  - coach_plan\n  evidence: https://pocketcaddie.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/pocketcaddie-io/authentication/pocketcaddie-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Golf
- Sports
- Fitness
- Mobile App
- Coaching
- MCP
- AI Assistant
---
