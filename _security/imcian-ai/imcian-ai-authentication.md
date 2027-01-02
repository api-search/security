---
anonymous_access: true
api_key_in: []
api_specs:
- filename: imcian-ai-well-known-api-openapi.yml
  format: yaml
  label: Cian .well Known API
  slug: imcian-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imcian-ai/openapi/imcian-ai-well-known-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cian Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cian declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Cian
provider_slug: imcian-ai
scheme_count: 2
schemes:
- applies_to:
  - https://imcian.ai/.well-known/cian-public-content
  - https://imcian.ai/mcp
  evidence: https://github.com/euros-cian/cian-public-guide-mcp
  name: none
  type: none
- applies_to:
  - https://imcian.ai/agent-api/readiness
  authorization_endpoint: https://app.imcian.ai/agent-access/
  bearer_methods:
  - header
  flow: Register with the customer email as a login hint, the customer signs in and enters a six-digit code to approve one website, the agent polls the token endpoint (at most every five seconds) with the claim token; tokens are renewed by a jwt-bearer exchange of the identity_assertion and expire after an hour.
  grant_types:
  - urn:workos:agent-auth:grant-type:claim
  - urn:ietf:params:oauth:grant-type:jwt-bearer
  issuer: https://imcian.ai
  jwks_uri: https://app.imcian.ai/account-api/agent-access/jwks
  name: agent-access
  registration_endpoint: https://app.imcian.ai/account-api/agent-access/register
  revocation_endpoint: https://app.imcian.ai/account-api/agent-access/revoke
  scopes:
  - readiness:read
  token_endpoint: https://app.imcian.ai/account-api/agent-access/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: imcian-ai-authentication
source_filename: imcian-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://imcian.ai/auth.md; https://imcian.ai/.well-known/oauth-authorization-server; https://imcian.ai/.well-known/oauth-protected-resource\ndocs: https://imcian.ai/auth.md\nsummary: The public guide OpenAPI, MCP server and A2A endpoint need no authentication. A separate agent-access flow lets a\n  website owner authorise an agent to read the saved readiness report for one website (GET https://imcian.ai/agent-api/readiness\n  with a bearer token, scope readiness:read).\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://imcian.ai/.well-known/cian-public-content\n  - https://imcian.ai/mcp\n  evidence: https://github.com/euros-cian/cian-public-guide-mcp\n- name: agent-access\n  type: oauth2\n  bearer_methods:\n  - header\n  issuer: https://imcian.ai\n  authorization_endpoint: https://app.imcian.ai/agent-access/\n  token_endpoint: https://app.imcian.ai/account-api/agent-access/token\n  registration_endpoint: https://app.imcian.ai/account-api/agent-access/register\n\
  \  revocation_endpoint: https://app.imcian.ai/account-api/agent-access/revoke\n  jwks_uri: https://app.imcian.ai/account-api/agent-access/jwks\n  grant_types:\n  - urn:workos:agent-auth:grant-type:claim\n  - urn:ietf:params:oauth:grant-type:jwt-bearer\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - readiness:read\n  flow: Register with the customer email as a login hint, the customer signs in and enters a six-digit code to approve one\n    website, the agent polls the token endpoint (at most every five seconds) with the claim token; tokens are renewed by a\n    jwt-bearer exchange of the identity_assertion and expire after an hour.\n  applies_to:\n  - https://imcian.ai/agent-api/readiness\n"
source_yaml_url: https://artifacts.apis.io/imcian-ai/authentication/imcian-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Websites
- MCP
- A2A
- Wales
- Conversational AI
---
