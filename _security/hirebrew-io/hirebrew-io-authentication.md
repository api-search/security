---
anonymous_access: true
api_key_in: []
api_specs:
- filename: hirebrew-io-openapi-generated.yml
  format: yaml
  label: HireBrew Jobs API
  slug: hirebrew-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hirebrew-io/openapi/_ae-authored/hirebrew-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: HireBrew Authentication
name_suffix: Authentication
oauth_flows: []
overview: HireBrew declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: HireBrew
provider_slug: hirebrew-io
scheme_count: 3
schemes:
- applies_to: Public REST API (https://hirebrew.io/v1)
  description: '"Public REST API, JSON, read without an account within the anonymous limits" (llms.txt).'
  name: anonymous
  type: none
- applies_to: MCP server https://hirebrew.io/mcp
  client_id_metadata_document_supported: true
  evidence: https://hirebrew.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://hirebrew.io/oauth/authorize
      pkce: S256
      registrationUrl: https://hirebrew.io/oauth/register
      revocationUrl: https://hirebrew.io/oauth/revoke
      scopes:
      - jobs:read
      - matching:read
      - applications:read
      - applications:write
      - resume:read
      - resume:write
      - application_facts:read
      - application_facts:write
      - application_answers:read
      - application_answers:write
      tokenUrl: https://hirebrew.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: MCP server
  description: '"a scoped personal token (Authorization: Bearer)" created in account settings (/account/ai) (llms.txt).'
  name: personal-token
  scheme: bearer
  type: http
slug: hirebrew-io-authentication
source_filename: hirebrew-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: HireBrew authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://hirebrew.io/llms.txt\n- https://hirebrew.io/.well-known/oauth-protected-resource\n- https://hirebrew.io/.well-known/oauth-authorization-server\n- https://hirebrew.io/static/skills/hirebrew/SKILL.md\ndocs: https://hirebrew.io/llms.txt\nschemes:\n- name: anonymous\n  type: none\n  applies_to: Public REST API (https://hirebrew.io/v1)\n  description: '\"Public REST API, JSON, read without an account within the anonymous limits\" (llms.txt).'\n- name: oauth2\n  type: oauth2\n  applies_to: MCP server https://hirebrew.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://hirebrew.io/oauth/authorize\n      tokenUrl: https://hirebrew.io/oauth/token\n      revocationUrl: https://hirebrew.io/oauth/revoke\n      registrationUrl: https://hirebrew.io/oauth/register\n      pkce: S256\n      scopes:\n      - jobs:read\n      - matching:read\n      - applications:read\n      - applications:write\n\
  \      - resume:read\n      - resume:write\n      - application_facts:read\n      - application_facts:write\n      - application_answers:read\n      - application_answers:write\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  client_id_metadata_document_supported: true\n  evidence: https://hirebrew.io/.well-known/oauth-authorization-server\n- name: personal-token\n  type: http\n  scheme: bearer\n  applies_to: MCP server\n  description: '\"a scoped personal token (Authorization: Bearer)\" created in account settings (/account/ai) (llms.txt).'\n"
source_yaml_url: https://artifacts.apis.io/hirebrew-io/authentication/hirebrew-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Job
- Job Search
- Recruiting
- Careers
- MCP
- Labor Market
---
