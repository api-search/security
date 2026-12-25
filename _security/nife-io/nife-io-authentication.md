---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nife-io-openapi-generated.yml
  format: yaml
  label: Nife K8s Logs API
  slug: nife-io-k8s-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nife-io/openapi/_ae-authored/nife-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Nife Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nife declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Nife
provider_slug: nife-io
scheme_count: 2
schemes:
- applies_to:
  - Nife K8s Logs API (https://api.nife.io/v1/k8s/logs)
  - Nife GraphQL API (https://api.nife.io/graphql)
  - hosted MCP server
  expiry: Dashboard offers token expiry "1 Hour and 1000 Hours"; the CLI takes --expiry-time (e.g. 24h, 2160h).
  header: 'Authorization: Bearer YOUR_ACCESS_TOKEN'
  in: header
  name: bearer
  scheme: bearer
  token_source: Dashboard Token Management page, or nifectl auth token
  type: http
- applies_to:
  - hosted MCP server https://mcp.on.nifetency.com/mcp
  description: Clients without header support (Claude connectors) are redirected to the Nife sign-in page (password, MFA or SSO) and approve the connection.
  name: oauth-sign-in
  source: https://docs.nife.io/mcp-server/overview
  type: interactive
slug: nife-io-authentication
source_filename: nife-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Nife authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.nife.io/K8s-Logs/API-Reference\ndocs: https://docs.nife.io/UI-Guide/Access-Tokens\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: 'Authorization: Bearer YOUR_ACCESS_TOKEN'\n  applies_to: [Nife K8s Logs API (https://api.nife.io/v1/k8s/logs), Nife GraphQL API (https://api.nife.io/graphql), hosted MCP server]\n  token_source: Dashboard Token Management page, or nifectl auth token\n  expiry: 'Dashboard offers token expiry \"1 Hour and 1000 Hours\"; the CLI takes --expiry-time (e.g. 24h, 2160h).'\n- name: oauth-sign-in\n  type: interactive\n  applies_to: [hosted MCP server https://mcp.on.nifetency.com/mcp]\n  description: Clients without header support (Claude connectors) are redirected to the Nife sign-in page (password, MFA or SSO) and approve the connection.\n  source: https://docs.nife.io/mcp-server/overview\nnotes: Tokens are also used for CI/CD (NIFE_ACCESS_TOKEN\
  \ secret) and for logging into Nife-Cost. No OAuth scopes are documented; tokens carry the account's full permissions (\"the assistant can only do what your account can do\").\n"
source_yaml_url: https://artifacts.apis.io/nife-io/authentication/nife-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cloud Deployment
- Edge Computing
- Kubernetes
- Multi-Cloud
- Model Context Protocol
- DevOps
- Cloud Cost Management
---
