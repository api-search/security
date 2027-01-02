---
anonymous_access: false
api_key_in: []
api_specs:
- filename: arkwarden-io-openapi-generated.yml
  format: yaml
  label: ArkWarden API
  slug: arkwarden-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arkwarden-io/openapi/_ae-authored/arkwarden-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ArkWarden Authentication
name_suffix: Authentication
oauth_flows: []
overview: ArkWarden declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ArkWarden
provider_slug: arkwarden-io
scheme_count: 2
schemes:
- env: ARKWARDEN_API_TOKEN
  issued_at: Dashboard → Settings → Tokens
  name: organisationToken
  note: remediate:write can only be held by a token a person created; graph:read is created by an Admin. A token bound to one repository sees only that repository.
  scheme: bearer
  scopes:
  - evidence:read
  - remediate:write
  - graph:read
  token_prefix: akw_
  type: http
- header: X-GitHub-OIDC-Token
  in: header
  name: githubOidc
  note: GitHub Actions OIDC token (audience arkwarden-import-api:https://arkwarden.io) exchanged at POST https://arkwarden.io/api/v1/session for a one-time run claim; no token secret is stored.
  type: apiKey
slug: arkwarden-io-authentication
source_filename: arkwarden-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://arkwarden.io/docs/mcp-cloud\n- https://arkwarden.io/docs/pr-review\ndocs: https://arkwarden.io/docs/mcp-cloud\nschemes:\n- name: organisationToken\n  type: http\n  scheme: bearer\n  token_prefix: akw_\n  issued_at: Dashboard → Settings → Tokens\n  env: ARKWARDEN_API_TOKEN\n  scopes:\n  - evidence:read\n  - remediate:write\n  - graph:read\n  note: remediate:write can only be held by a token a person created; graph:read is created by an Admin. A token bound to one repository sees only that repository.\n- name: githubOidc\n  type: apiKey\n  in: header\n  header: X-GitHub-OIDC-Token\n  note: GitHub Actions OIDC token (audience arkwarden-import-api:https://arkwarden.io) exchanged at POST https://arkwarden.io/api/v1/session for a one-time run claim; no token secret is stored.\n"
source_yaml_url: https://artifacts.apis.io/arkwarden-io/authentication/arkwarden-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Infrastructure as Code
- Terraform
- OpenTofu
- Cloud Security
- Compliance
- MCP
- DevOps
---
