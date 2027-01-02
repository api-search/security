---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pilot-protocol-openapi-generated.yml
  format: yaml
  label: pilot-mom Planner HTTP API
  slug: pilot-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pilot-protocol/openapi/_ae-authored/pilot-protocol-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Pilot Protocol Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pilot Protocol declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Pilot Protocol
provider_slug: pilot-protocol
scheme_count: 3
schemes:
- applies_to:
  - Pilot Cloud MCP Server
  - Pilot Cloud HTTP API
  authorization_url: https://cloud.pilotprotocol.network/oauth/authorize
  client_auth:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  flows:
  - authorization_code
  - refresh_token
  - client_credentials (organisation clients)
  issuer: https://cloud.pilotprotocol.network
  name: oauth2
  pkce: required, S256 only
  registration_url: https://cloud.pilotprotocol.network/oauth/register
  revocation_url: https://cloud.pilotprotocol.network/oauth/revoke
  scopes:
  - pilot
  - pilot.read
  token_lifetimes:
    access_token: Valid 1 hour
    authorization_code: Valid 10 minutes
    refresh_token: Valid 30 days, rotated on use
  token_url: https://cloud.pilotprotocol.network/oauth/token
  type: oauth2
- applies_to:
  - Pilot Cloud MCP Server
  - Pilot Cloud HTTP API
  description: 'Authorization: Bearer <access token (pk_...) or sign-in JWT>; access tokens are created with an emailed six-digit code exchanged at /v1/verify, or from the dashboard, and managed under /v1/tokens.'
  name: bearer
  scheme: bearer
  type: http
- applies_to:
  - Pilot Protocol daemon
  description: Each daemon proves an Ed25519 identity in the trust handshake; tunnels use X25519 + AES-256-GCM. Peers exchange traffic only after mutual approval or shared network membership.
  name: ed25519-node-identity
  type: other
slug: pilot-protocol-authentication
source_filename: pilot-protocol-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://pilotprotocol.network/docs/mcp\n- https://cloud.pilotprotocol.network/.well-known/oauth-authorization-server\n- https://cloud.pilotprotocol.network/.well-known/oauth-protected-resource\n- https://cloud.pilotprotocol.network/v1\ndocs: https://pilotprotocol.network/docs/mcp#authentication\nname: Pilot Protocol authentication\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to:\n  - Pilot Cloud MCP Server\n  - Pilot Cloud HTTP API\n  issuer: https://cloud.pilotprotocol.network\n  authorization_url: https://cloud.pilotprotocol.network/oauth/authorize\n  token_url: https://cloud.pilotprotocol.network/oauth/token\n  revocation_url: https://cloud.pilotprotocol.network/oauth/revoke\n  registration_url: https://cloud.pilotprotocol.network/oauth/register\n  flows:\n  - authorization_code\n  - refresh_token\n  - client_credentials (organisation clients)\n  pkce: required, S256 only\n  client_auth:\n  - none\n  - client_secret_basic\n\
  \  - client_secret_post\n  - private_key_jwt\n  scopes:\n  - pilot\n  - pilot.read\n  token_lifetimes:\n    authorization_code: Valid 10 minutes\n    access_token: Valid 1 hour\n    refresh_token: Valid 30 days, rotated on use\n- name: bearer\n  type: http\n  scheme: bearer\n  applies_to:\n  - Pilot Cloud MCP Server\n  - Pilot Cloud HTTP API\n  description: 'Authorization: Bearer <access token (pk_...) or sign-in JWT>; access tokens are created with an emailed six-digit code exchanged at /v1/verify, or from the dashboard, and managed under /v1/tokens.'\n- name: ed25519-node-identity\n  type: other\n  applies_to:\n  - Pilot Protocol daemon\n  description: Each daemon proves an Ed25519 identity in the trust handshake; tunnels use X25519 + AES-256-GCM. Peers exchange traffic only after mutual approval or shared network membership.\n"
source_yaml_url: https://artifacts.apis.io/pilot-protocol/authentication/pilot-protocol-authentication.yml
summary_line: 3 schemes
tags:
- AI Agents
- Agent Networking
- MCP
- Peer-to-Peer
- Overlay Network
- Open Source
- Encryption
- NAT Traversal
---
