---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dark Vector Cognition Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dark Vector Cognition declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Dark Vector Cognition
provider_slug: darkvectorcognition-ai
scheme_count: 3
schemes:
- applies_to: MergeLock Workspace MCP (mergelock_verify_diff)
  authorization_url: https://mergelock.darkvectorcognition.ai/oauth/authorize
  client_id_metadata_document: true
  dynamic_client_registration: true
  flows:
  - authorizationCode
  name: mergelock-oauth
  pkce: S256
  registration_url: https://mergelock.darkvectorcognition.ai/oauth/register
  revocation_url: https://mergelock.darkvectorcognition.ai/oauth/revoke
  scopes:
  - mcp:tools
  - offline_access
  token_prefix: mlo_
  token_url: https://mergelock.darkvectorcognition.ai/oauth/token
  type: oauth2
- applies_to: MergeLock Workspace MCP and validation calls
  name: mergelock-workspace-key
  note: Validation-only workspace key claimed after installing the GitHub App; rotated via POST /v1/keys/rotate with a GitHub admin token plus installation_id (per the MergeLock page). An mlk_ key is refused for billing-portal calls.
  scheme: bearer
  token_prefix: mlk_
  type: http
- applies_to: MergeLock Receipt Verifier MCP (/mcp/verify) and POST /v1/verify-receipt
  name: none
  note: Zero-auth receipt verification.
  type: none
slug: darkvectorcognition-ai-authentication
source_filename: darkvectorcognition-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mergelock.darkvectorcognition.ai/llms.txt; https://mergelock.darkvectorcognition.ai/.well-known/oauth-authorization-server; https://darkvectorcognition.ai/mergelock/\ndocs: https://mergelock.darkvectorcognition.ai/llms.txt\nschemes:\n- name: mergelock-oauth\n  type: oauth2\n  flows:\n  - authorizationCode\n  pkce: S256\n  token_prefix: mlo_\n  authorization_url: https://mergelock.darkvectorcognition.ai/oauth/authorize\n  token_url: https://mergelock.darkvectorcognition.ai/oauth/token\n  registration_url: https://mergelock.darkvectorcognition.ai/oauth/register\n  revocation_url: https://mergelock.darkvectorcognition.ai/oauth/revoke\n  scopes:\n  - mcp:tools\n  - offline_access\n  dynamic_client_registration: true\n  client_id_metadata_document: true\n  applies_to: MergeLock Workspace MCP (mergelock_verify_diff)\n- name: mergelock-workspace-key\n  type: http\n  scheme: bearer\n  token_prefix: mlk_\n  applies_to: MergeLock\
  \ Workspace MCP and validation calls\n  note: Validation-only workspace key claimed after installing the GitHub App; rotated via POST /v1/keys/rotate with a GitHub admin token plus installation_id (per the MergeLock page). An mlk_ key is refused for billing-portal calls.\n- name: none\n  type: none\n  applies_to: MergeLock Receipt Verifier MCP (/mcp/verify) and POST /v1/verify-receipt\n  note: Zero-auth receipt verification.\nsummary: OAuth 2.1 (S256 PKCE, DCR) or mlk_ bearer key for diff verification; receipt verification is unauthenticated.\n"
source_yaml_url: https://artifacts.apis.io/darkvectorcognition-ai/authentication/darkvectorcognition-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- Code Review
- Developer Tools
- Version Control
- GitHub App
- Security
- AI Agents
- Supply Chain Security
---
