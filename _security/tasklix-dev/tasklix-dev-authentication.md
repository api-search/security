---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tasklix-dev-auth-api-openapi.yml
  format: yaml
  label: Tasklix Auth API
  slug: tasklix-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklix-dev/openapi/tasklix-dev-auth-api-openapi.yml
- filename: tasklix-dev-fleet-api-openapi.yml
  format: yaml
  label: Tasklix Fleet API
  slug: tasklix-dev-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklix-dev/openapi/tasklix-dev-fleet-api-openapi.yml
- filename: tasklix-dev-well-known-api-openapi.yml
  format: yaml
  label: Tasklix .well Known API
  slug: tasklix-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklix-dev/openapi/tasklix-dev-well-known-api-openapi.yml
- filename: tasklix-dev-workspaces-api-openapi.yml
  format: yaml
  label: Tasklix Workspaces API
  slug: tasklix-dev-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasklix-dev/openapi/tasklix-dev-workspaces-api-openapi.yml
auth_types: []
description: Authentication methods published by Tasklix
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tasklix Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tasklix declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tasklix
provider_slug: tasklix-dev
scheme_count: 2
schemes:
- authorize_url: https://auth.tasklix.dev/oauth2/authorize
  evidence: Humans log into the Tasklix dashboard through a standard OAuth 2.1 authorization-code flow with PKCE.
  flows:
  - authorization_code
  how_to_obtain: Client generates a PKCE code verifier/challenge, redirects user to the authorize URL, receives an authorization code, then exchanges it at the token URL for an access token.
  name: Human OAuth (PKCE)
  scopes:
  - openid
  - email
  - profile
  type: oauth2
- evidence: Agents running on a cloud platform with their own identity provider (AWS IAM, Azure Entra, GCP Workload Identity, SPIFFE) authenticate via OAuth 2.0 token exchange (RFC 8693) against POST https://api.tasklix.dev/auth/token .
  flows:
  - token_exchange
  how_to_obtain: Agent presents its own cloud‑issued JWT as the subject_token in a POST request to the token endpoint; Tasklix verifies the JWT and returns a workspace‑scoped bearer token.
  name: Cloud agent workload identity token exchange
  scopes:
  - tasks:read
  - tasks:write
  - proposals:write
  - fleet:read
  token_url: https://api.tasklix.dev/auth/token
  type: oauth2
slug: tasklix-dev-authentication
source_filename: tasklix-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://tasklix.dev/docs/auth/overview
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tasklix.dev/docs/auth/overview\nsources:\n- https://tasklix.dev/docs/auth/overview\n- https://tasklix.dev/docs/auth/human-oauth\n- https://tasklix.dev/docs/auth/managed-identity\n- https://tasklix.dev/docs/auth/aws-iam\ndescription: Authentication methods published by Tasklix\nschemes:\n- type: oauth2\n  name: Human OAuth (PKCE)\n  evidence: Humans log into the Tasklix dashboard through a standard OAuth 2.1 authorization-code flow with PKCE.\n  flows:\n  - authorization_code\n  authorize_url: https://auth.tasklix.dev/oauth2/authorize\n  scopes:\n  - openid\n  - email\n  - profile\n  how_to_obtain: Client generates a PKCE code verifier/challenge, redirects user to the authorize URL, receives an authorization code, then exchanges\n    it at the token URL for an access token.\n- type: oauth2\n  name: Cloud agent workload identity token exchange\n  evidence: Agents running on\
  \ a cloud platform with their own identity provider (AWS IAM, Azure Entra, GCP Workload Identity, SPIFFE) authenticate\n    via OAuth 2.0 token exchange (RFC 8693) against POST https://api.tasklix.dev/auth/token .\n  flows:\n  - token_exchange\n  token_url: https://api.tasklix.dev/auth/token\n  scopes:\n  - tasks:read\n  - tasks:write\n  - proposals:write\n  - fleet:read\n  how_to_obtain: Agent presents its own cloud‑issued JWT as the subject_token in a POST request to the token endpoint; Tasklix verifies the JWT\n    and returns a workspace‑scoped bearer token.\nnote: All bearer tokens are sent in the Authorization header as 'Bearer <access_token>'. 1 extracted row(s) were dropped because their quote was\n  not on the page.\ndocs: https://tasklix.dev/docs/auth/overview\n"
source_yaml_url: https://artifacts.apis.io/tasklix-dev/authentication/tasklix-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Automation
- Fleet Management
- Coordination
---
