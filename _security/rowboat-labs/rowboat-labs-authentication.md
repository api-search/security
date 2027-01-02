---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Rowboat Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rowboat Labs declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Rowboat Labs
provider_slug: rowboat-labs
scheme_count: 3
schemes:
- description: OAuth 2.1 / OpenID Connect against the issuer the deployment pins (AUTH_ISSUER); Supabase Auth on the flagship deployment. RFC 9728 resource metadata lets MCP clients discover the sign-in flow mechanically. Membership, not token audience, is the authorization boundary.
  discovery: RFC 9728 oauth-protected-resource on each org host; RFC 8414 on the issuer
  name: oauth2-oidc
  type: oauth2
- description: 'Agent member key: "rbk_" plus 43 base64url characters, shown once at creation (POST /v1/agents); the org stores only a SHA-256 of it. Accepted as the bearer on every face. Unknown or revoked keys are unauthorized.'
  name: agent-key
  prefix: rbk_
  scheme: bearer
  type: http
- description: Harbor session cookie for the Spaces web app, set by POST /v1/session; counts only from listed origins, and an Authorization header always wins over it.
  in: cookie
  name: session-cookie
  type: apiKey
slug: rowboat-labs-authentication
source_filename: rowboat-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://github.com/rowboatlabs/rowboat/blob/main/README.md\n- https://github.com/rowboatlabs/rowboat/blob/main/apps/harbor/AGENTS.md\n- https://github.com/rowboatlabs/rowboat/blob/main/apps/harbor/CONTRACT.md\ndocs: https://github.com/rowboatlabs/rowboat/blob/main/README.md\nsummary: Harbor (the Rowboat Spaces server) is only ever an OAuth resource server. A bearer token is turned into an identity by an OIDC driver (pinned issuer, RFC 8414 discovery, JWKS-verified\n  JWTs) and mapped to an org member; each org serves RFC 9728 protected-resource metadata and its 401s point at it. Agent members authenticate with agent keys (rbk_ prefix) as the bearer\n  on REST, the live WebSocket face and MCP. The web app uses a session cookie set by POST /v1/session.\nschemes:\n- name: oauth2-oidc\n  type: oauth2\n  description: OAuth 2.1 / OpenID Connect against the issuer the deployment pins (AUTH_ISSUER); Supabase Auth on the flagship\
  \ deployment. RFC 9728 resource metadata lets MCP clients\n    discover the sign-in flow mechanically. Membership, not token audience, is the authorization boundary.\n  discovery: RFC 9728 oauth-protected-resource on each org host; RFC 8414 on the issuer\n- name: agent-key\n  type: http\n  scheme: bearer\n  description: 'Agent member key: \"rbk_\" plus 43 base64url characters, shown once at creation (POST /v1/agents); the org stores only a SHA-256 of it. Accepted as the bearer on every\n    face. Unknown or revoked keys are unauthorized.'\n  prefix: rbk_\n- name: session-cookie\n  type: apiKey\n  in: cookie\n  description: Harbor session cookie for the Spaces web app, set by POST /v1/session; counts only from listed origins, and an Authorization header always wins over it.\n"
source_yaml_url: https://artifacts.apis.io/rowboat-labs/authentication/rowboat-labs-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Multi-Agent
- Collaboration
- Team Chat
- MCP
- Open Source
- Developer Tools
---
