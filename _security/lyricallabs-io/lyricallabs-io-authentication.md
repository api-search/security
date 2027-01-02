---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Lyrical Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lyrical Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Lyrical Labs
provider_slug: lyricallabs-io
scheme_count: 1
schemes:
- applies_to: https://frozen-springs-61240.herokuapp.com/mcp
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://frozen-springs-61240.herokuapp.com/oauth/music/authorize
      refreshUrl: https://frozen-springs-61240.herokuapp.com/oauth/music/token
      scopes:
        music:studio: Access to the user's Lyrical Labs music studio (scope name as published; no description is published)
      tokenUrl: https://frozen-springs-61240.herokuapp.com/oauth/music/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://frozen-springs-61240.herokuapp.com
  name: oauth2
  pkce: S256
  registration_endpoint: https://frozen-springs-61240.herokuapp.com/oauth/music/register
  token_endpoint_auth_methods:
  - none
  token_lifetime_note: Connections expire after 90 days (https://lyricallabs.io/privacy).
  type: oauth2
slug: lyricallabs-io-authentication
source_filename: lyricallabs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://frozen-springs-61240.herokuapp.com/.well-known/oauth-authorization-server\n- https://frozen-springs-61240.herokuapp.com/.well-known/oauth-protected-resource\n- https://lyricallabs.io/connect/music\ndocs: https://lyricallabs.io/connect/music\nsummary: The Lyrical Labs Studio MCP server is protected by OAuth 2.0. An anonymous initialize returns 401 with a\n  WWW-Authenticate Bearer challenge pointing at the protected-resource metadata; clients register dynamically and\n  sign in to a Lyrical Labs account (authorization code with PKCE). The privacy policy states connections expire\n  after 90 days and can be revoked on the AI connections page.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://frozen-springs-61240.herokuapp.com/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://frozen-springs-61240.herokuapp.com/oauth/music/authorize\n      tokenUrl: https://frozen-springs-61240.herokuapp.com/oauth/music/token\n\
  \      refreshUrl: https://frozen-springs-61240.herokuapp.com/oauth/music/token\n      scopes:\n        music:studio: Access to the user's Lyrical Labs music studio (scope name as published; no description is published)\n  registration_endpoint: https://frozen-springs-61240.herokuapp.com/oauth/music/register\n  grant_types: [authorization_code, refresh_token]\n  pkce: S256\n  token_endpoint_auth_methods: [none]\n  bearer_methods: [header]\n  issuer: https://frozen-springs-61240.herokuapp.com\n  token_lifetime_note: Connections expire after 90 days (https://lyricallabs.io/privacy).\n"
source_yaml_url: https://artifacts.apis.io/lyricallabs-io/authentication/lyricallabs-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Music
- Songwriting
- Audio
- Generative AI
- MCP
- Lyrics
---
