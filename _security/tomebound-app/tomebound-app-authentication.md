---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tomebound Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tomebound declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tomebound
provider_slug: tomebound-app
scheme_count: 2
schemes:
- authorize_url: https://api.tomebound.app/authorize
  evidence: OAuth sign-in opens Tomebound in your browser. Check the client name, redirect host, and requested access before choosing Approve.
  flows:
  - authorization_code
  how_to_obtain: User is redirected to the authorization endpoint, approves access, and receives an authorization code which is exchanged at the token endpoint for an access token.
  name: OAuth 2.0
  scopes:
  - collection.read
  - collection.write
  type: oauth2
- evidence: bearer_methods_supported ["header"]
  header: Authorization
  how_to_obtain: Create a personal access token in Tomebound Settings → Access tokens and provide it as a Bearer token in the Authorization header.
  name: Bearer Token
  type: http-bearer
slug: tomebound-app-authentication
source_filename: tomebound-app-authentication.yml
source_heading: Authentication Profile
source_url: https://api.tomebound.app/.well-known/oauth-protected-resource/mcp
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.tomebound.app/.well-known/oauth-protected-resource/mcp\nsources:\n- https://api.tomebound.app/.well-known/oauth-protected-resource/mcp\n- https://api.tomebound.app/.well-known/oauth-authorization-server\n- https://tomebound.app/integrations\nschemes:\n- type: oauth2\n  name: OAuth 2.0\n  evidence: OAuth sign-in opens Tomebound in your browser. Check the client name, redirect host, and requested access before choosing Approve.\n  flows:\n  - authorization_code\n  authorize_url: https://api.tomebound.app/authorize\n  scopes:\n  - collection.read\n  - collection.write\n  how_to_obtain: User is redirected to the authorization endpoint, approves access, and receives an authorization code which is exchanged at the\n    token endpoint for an access token.\n- type: http-bearer\n  name: Bearer Token\n  evidence: bearer_methods_supported [\"header\"]\n  header: Authorization\n\
  \  how_to_obtain: Create a personal access token in Tomebound Settings → Access tokens and provide it as a Bearer token in the Authorization header.\ndocs: https://api.tomebound.app/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/tomebound-app/authentication/tomebound-app-authentication.yml
summary_line: 2 schemes
tags:
- Magic
- Collectibles
- Deck Management
- Price Tracking
- Community
---
