---
anonymous_access: false
api_key_in: []
api_specs:
- filename: codeotter-io-openapi-generated.yml
  format: yaml
  label: CodeOtter Self-Hosted Server HTTP Endpoints
  slug: codeotter-server-http-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeotter-io/openapi/_ae-authored/codeotter-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CodeOtter Authentication
name_suffix: Authentication
oauth_flows: []
overview: CodeOtter declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CodeOtter
provider_slug: codeotter-io
scheme_count: 2
schemes:
- applies_to: POST /mcp on a self-hosted CodeOtter server
  description: Created under Settings -> Workspace -> MCP connections; shown once, only a hash is kept; acts as the creating account with its role and repositories, only on /mcp; at most 20 tokens per account; any other bearer value gets 401, a revoked token answers 401 "Invalid or revoked MCP token".
  name: MCP access token
  scheme: bearer
  token_prefix: cot_
  type: http
- description: Without a bearer header, the web app's pr_auth sign-in cookie is accepted on /mcp.
  in: cookie
  name: Web app session cookie
  parameter: pr_auth
  type: apiKey
slug: codeotter-io-authentication
source_filename: codeotter-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: CodeOtter authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.codeotter.io/docs/mcp#create-an-access-token\ndocs: https://docs.codeotter.io/docs/mcp#create-an-access-token\nschemes:\n- name: MCP access token\n  type: http\n  scheme: bearer\n  applies_to: POST /mcp on a self-hosted CodeOtter server\n  token_prefix: cot_\n  description: Created under Settings -> Workspace -> MCP connections; shown once, only a hash is kept; acts as the creating account with its role and repositories, only on /mcp; at most 20 tokens per account; any other bearer value gets 401, a revoked token answers 401 \"Invalid or revoked MCP token\".\n- name: Web app session cookie\n  type: apiKey\n  in: cookie\n  parameter: pr_auth\n  description: Without a bearer header, the web app's pr_auth sign-in cookie is accepted on /mcp.\nsign_in:\n  docs: https://docs.codeotter.io/docs/sign-in\n  providers: [GitHub, Forgejo, Gitea, GitLab, Bitbucket, Microsoft, OpenID Connect]\n\
  \  note: OAuth uses PKCE with single-use, expiring server-side state, and password sign-in is disabled.\n"
source_yaml_url: https://artifacts.apis.io/codeotter-io/authentication/codeotter-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Code Review
- Pull Requests
- Developer Tools
- Artificial Intelligence
- MCP
- Self-Hosted
- Open Source
---
