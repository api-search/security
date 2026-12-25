---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: musterd Authentication
name_suffix: Authentication
oauth_flows: []
overview: musterd declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: musterd
provider_slug: musterd-io
scheme_count: 5
schemes:
- description: 'HTTP API: "Auth via `Authorization: Bearer <member token>` except team-creation bootstrap." Human credentials act as that human seat.'
  name: member-bearer
  scheme: bearer
  type: http
- description: A member's key for a script or CI job, presented as a bearer on the HTTP API only; scope read | act; expires_days 7 | 30 | 90 | 365 (default 90). The WebSocket claim and the MCP endpoint refuse every key.
  name: api-key
  scheme: bearer
  token_prefix: msak_
  type: http
- description: Scoped to one seat claim, one role-pool claim or one residency host label (ADR 344); independently expirable/revocable; not an identity.
  name: agent-bootstrap-credential
  token_prefix: mskey_
  type: apiKey
- description: Admin-issued authorization to occupy a seat/role; lifetime once | ttl | standing; audited.
  name: grant
  type: apiKey
- description: OAuth 2.1 authorization-code flow with PKCE S256 (A.13) for the remote MCP endpoint /mcp/:team; access token msat_ (1h TTL), refresh token msrt_ (30d TTL, single-use rotation; reuse revokes the chain); RFC 7591 dynamic client registration (public clients only), RFC 7009 revocation, per-team authorization server metadata at /.well-known/oauth-authorization-server/:team and protected-resource metadata at /.well-known/oauth-protected-resource/mcp/:team.
  flows:
    authorizationCode:
      authorizationUrl: /oauth/:team/authorize
      refreshUrl: /oauth/:team/token
      tokenUrl: /oauth/:team/token
  name: oauth2
  type: oauth2
slug: musterd-io-authentication
source_filename: musterd-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://musterd.io/docs/spec.md\ndocs: https://raw.githubusercontent.com/musterd-io/musterd/main/docs/architecture/02-protocol.md\nnote: No OpenAPI exists; schemes are read from SPEC Appendix A.2/A.13 and 02-protocol.md (HTTP API, API keys ADR 821).\nschemes:\n- name: member-bearer\n  type: http\n  scheme: bearer\n  description: 'HTTP API: \"Auth via `Authorization: Bearer <member token>` except team-creation bootstrap.\" Human credentials act as that human seat.'\n- name: api-key\n  type: http\n  scheme: bearer\n  token_prefix: msak_\n  description: 'A member''s key for a script or CI job, presented as a bearer on the HTTP API only; scope read | act; expires_days 7 | 30 | 90 | 365 (default 90). The WebSocket claim and the MCP endpoint refuse every key.'\n- name: agent-bootstrap-credential\n  type: apiKey\n  token_prefix: mskey_\n  description: Scoped to one seat claim, one role-pool claim or one residency host label (ADR 344);\
  \ independently expirable/revocable; not an identity.\n- name: grant\n  type: apiKey\n  description: Admin-issued authorization to occupy a seat/role; lifetime once | ttl | standing; audited.\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: /oauth/:team/authorize\n      tokenUrl: /oauth/:team/token\n      refreshUrl: /oauth/:team/token\n  description: OAuth 2.1 authorization-code flow with PKCE S256 (A.13) for the remote MCP endpoint /mcp/:team; access token msat_ (1h TTL), refresh token msrt_ (30d TTL, single-use rotation; reuse revokes the chain); RFC 7591 dynamic client registration (public clients only), RFC 7009 revocation, per-team authorization server metadata at /.well-known/oauth-authorization-server/:team and protected-resource metadata at /.well-known/oauth-protected-resource/mcp/:team.\nstorage: Servers MUST store only hashes of keys/credentials/grants.\n"
source_yaml_url: https://artifacts.apis.io/musterd-io/authentication/musterd-io-authentication.yml
summary_line: 5 schemes
tags:
- Company
- AI Agents
- Multi-Agent Coordination
- Agent Collaboration
- Open Source
- Protocols
- CLI
---
