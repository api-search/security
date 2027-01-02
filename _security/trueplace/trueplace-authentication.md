---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Trueplace Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trueplace declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Trueplace
provider_slug: trueplace
scheme_count: 2
schemes:
- applies_to: https://app.confetto.ai/mcp
  authorization_endpoint: https://clerk.confetto.ai/oauth/authorize
  bearer_methods:
  - header
  code_challenge_methods_supported:
  - S256
  grant_types_supported:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  issuer: https://clerk.confetto.ai
  name: Confetto OAuth (Clerk)
  registration_endpoint: https://clerk.confetto.ai/oauth/register
  required: false
  resource_scopes:
  - profile
  - email
  scopes_supported:
  - openid
  - profile
  - email
  - public_metadata
  - private_metadata
  - offline_access
  token_endpoint: https://clerk.confetto.ai/oauth/token
  type: oauth2
- applies_to: https://app.soreno.ai/mcp
  authorization_endpoint: https://clerk.soreno.ai/oauth/authorize
  bearer_methods:
  - header
  code_challenge_methods_supported:
  - S256
  grant_types_supported:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  issuer: https://clerk.soreno.ai
  name: Soreno OAuth (Clerk)
  registration_endpoint: https://clerk.soreno.ai/oauth/register
  required: false
  resource_scopes:
  - profile
  - email
  scopes_supported:
  - openid
  - profile
  - email
  - public_metadata
  - private_metadata
  - offline_access
  token_endpoint: https://clerk.soreno.ai/oauth/token
  type: oauth2
slug: trueplace-authentication
source_filename: trueplace-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://app.confetto.ai/.well-known/oauth-protected-resource\n- https://clerk.confetto.ai/.well-known/oauth-authorization-server\n- https://app.soreno.ai/.well-known/oauth-protected-resource\n- https://clerk.soreno.ai/.well-known/oauth-authorization-server\nsummary: The only programmatic surface is the two remote MCP servers. Their protected-resource metadata names a Clerk-hosted OAuth 2.0 authorization server per product with scopes profile and email and\n  bearer tokens in the Authorization header. Anonymous initialize and tools/list succeed; OAuth links a user account.\nschemes:\n- name: Confetto OAuth (Clerk)\n  type: oauth2\n  applies_to: https://app.confetto.ai/mcp\n  issuer: https://clerk.confetto.ai\n  authorization_endpoint: https://clerk.confetto.ai/oauth/authorize\n  token_endpoint: https://clerk.confetto.ai/oauth/token\n  registration_endpoint: https://clerk.confetto.ai/oauth/register\n  grant_types_supported:\n\
  \  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  code_challenge_methods_supported:\n  - S256\n  scopes_supported:\n  - openid\n  - profile\n  - email\n  - public_metadata\n  - private_metadata\n  - offline_access\n  resource_scopes:\n  - profile\n  - email\n  bearer_methods:\n  - header\n  required: false\n- name: Soreno OAuth (Clerk)\n  type: oauth2\n  applies_to: https://app.soreno.ai/mcp\n  issuer: https://clerk.soreno.ai\n  authorization_endpoint: https://clerk.soreno.ai/oauth/authorize\n  token_endpoint: https://clerk.soreno.ai/oauth/token\n  registration_endpoint: https://clerk.soreno.ai/oauth/register\n  grant_types_supported:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  code_challenge_methods_supported:\n  - S256\n  scopes_supported:\n  - openid\n  - profile\n  - email\n  - public_metadata\n  - private_metadata\n  - offline_access\n  resource_scopes:\n  - profile\n  - email\n  bearer_methods:\n\
  \  - header\n  required: false\n"
source_yaml_url: https://artifacts.apis.io/trueplace/authentication/trueplace-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Interview Preparation
- Education
- Healthcare Admissions
- Consulting
- MCP
- Voice AI
---
