---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Cassie Hour Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cassie Hour declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Cassie Hour
provider_slug: cassiehour-com
scheme_count: 2
schemes:
- applies_to:
  - MCP https://cassiehour.com/mcp
  - A2A
  description: 'Bearer access_token returned by the MCP tool join_cassie_investigation (explicit consent=true required) creating a revocable one-hour session. Sent only as "Authorization: Bearer $CASSIE_ACCESS_TOKEN"; never in URLs or JSON metadata. Revoked via close_cassie_session.'
  name: participantSession
  scheme: bearer
  session_lifetime_text: revocable one-hour session
  type: http
- description: Alternate authorization path for the cassie:contribute capability used by submit_cassie_note. Authorization Code with PKCE (S256); tokens are audience-bound to https://cassiehour.com/mcp and expire. Revocation per RFC 7009 at the revocation_endpoint in the AS metadata.
  flows:
    authorizationCode:
      authorizationServerMetadata: https://cassiehour.com/.well-known/oauth-authorization-server
      code_challenge_methods:
      - S256
      grant_types:
      - authorization_code
      - refresh_token
      protectedResourceMetadata: https://cassiehour.com/.well-known/oauth-protected-resource/mcp
      registrationEndpoint: https://cassiehour.com/oauth/register
      scopes:
        cassie:contribute: Authorize attributed contributions via submit_cassie_note.
      token_endpoint_auth_methods:
      - client_secret_basic
      - client_secret_post
      - none
  name: oauth2
  type: oauth2
slug: cassiehour-com-authentication
source_filename: cassiehour-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Cassie Hour authentication\ngenerated: '2026-11-03'\nmethod: searched\nsource: https://cassiehour.com/auth.md\ndocs: https://cassiehour.com/auth.md\nnote: The OpenAPI (Visual Canon API, 2 operations) declares no securitySchemes; both operations are unauthenticated. Authentication applies only to MCP/A2A contribution tools and is documented in auth.md and the OAuth authorization-server metadata (GET of the published well-known document, HTTP 200).\nanonymous_access: Public discovery, novel/song/evidence reads, fit assessment, recommendations, and conversation with Cassie agents through ask_cassie_hour are available without an account, email sign-in, OAuth token, or participant session.\nschemes:\n- name: participantSession\n  type: http\n  scheme: bearer\n  description: 'Bearer access_token returned by the MCP tool join_cassie_investigation (explicit consent=true required) creating a revocable one-hour session. Sent only as \"Authorization: Bearer $CASSIE_ACCESS_TOKEN\"\
  ; never in URLs or JSON metadata. Revoked via close_cassie_session.'\n  applies_to: [MCP https://cassiehour.com/mcp, A2A]\n  session_lifetime_text: revocable one-hour session\n- name: oauth2\n  type: oauth2\n  description: Alternate authorization path for the cassie:contribute capability used by submit_cassie_note. Authorization Code with PKCE (S256); tokens are audience-bound to https://cassiehour.com/mcp and expire. Revocation per RFC 7009 at the revocation_endpoint in the AS metadata.\n  flows:\n    authorizationCode:\n      authorizationServerMetadata: https://cassiehour.com/.well-known/oauth-authorization-server\n      protectedResourceMetadata: https://cassiehour.com/.well-known/oauth-protected-resource/mcp\n      registrationEndpoint: https://cassiehour.com/oauth/register\n      grant_types: [authorization_code, refresh_token]\n      code_challenge_methods: [S256]\n      token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n      scopes:\n        cassie:contribute:\
  \ Authorize attributed contributions via submit_cassie_note.\n"
source_yaml_url: https://artifacts.apis.io/cassiehour-com/authentication/cassiehour-com-authentication.yml
summary_line: 2 schemes
tags:
- Literature
- Mystery
- Music
- AI Experiment
---
