---
anonymous_access: false
api_key_in: []
api_specs:
- filename: heaven-dev-project-api-openapi.yml
  format: yaml
  label: Heaven Project API
  slug: heaven-dev-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-project-api-openapi.yml
- filename: heaven-dev-runs-api-openapi.yml
  format: yaml
  label: Heaven Runs API
  slug: heaven-dev-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-runs-api-openapi.yml
- filename: heaven-dev-sandbox-templates-api-openapi.yml
  format: yaml
  label: Heaven Sandbox Templates API
  slug: heaven-dev-sandbox-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-sandbox-templates-api-openapi.yml
- filename: heaven-dev-sandboxes-api-openapi.yml
  format: yaml
  label: Heaven Sandboxes API
  slug: heaven-dev-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-sandboxes-api-openapi.yml
- filename: heaven-dev-snapshots-api-openapi.yml
  format: yaml
  label: Heaven Snapshots API
  slug: heaven-dev-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-snapshots-api-openapi.yml
auth_types:
- http
- oauth2
- device-code
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Heaven Authentication
name_suffix: Authentication
oauth_flows: []
overview: Heaven secures its APIs with http, oauth2, and device-code across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Heaven
provider_slug: heaven-dev
scheme_count: 3
schemes:
- description: Project key sent in the Authorization header as a bearer token (HEAVEN_API_KEY). Keys are per project, Full access or Read-only, optional expiry, shown once.
  env_var: HEAVEN_API_KEY
  name: projectKey
  scheme: bearer
  sources:
  - openapi/heaven-dev-openapi.yml
  type: http
- description: MCP clients sign in through the browser and approve a project with Full access or Read-only; connections end after 90 days. Protected resource metadata at https://heaven.dev/.well-known/oauth-protected-resource names authorization server https://heaven.dev.
  docs: https://heaven.dev/docs/mcp
  name: mcp-oauth
  surface: mcp
  type: oauth2
- description: hvn auth login opens the browser; approve the code your terminal shows.
  docs: https://heaven.dev/docs/cli/auth
  name: cli-device-login
  surface: cli
  type: device-code
slug: heaven-dev-authentication
source_filename: heaven-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://heaven.dev/docs/keys\nsummary:\n  types:\n  - http\n  - oauth2\n  - device-code\nschemes:\n- name: projectKey\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/heaven-dev-openapi.yml\n  description: Project key sent in the Authorization header as a bearer token (HEAVEN_API_KEY). Keys are per project, Full access or Read-only, optional expiry, shown once.\n  env_var: HEAVEN_API_KEY\n- name: mcp-oauth\n  type: oauth2\n  description: MCP clients sign in through the browser and approve a project with Full access or Read-only; connections end after 90 days. Protected resource metadata at https://heaven.dev/.well-known/oauth-protected-resource\n    names authorization server https://heaven.dev.\n  surface: mcp\n  docs: https://heaven.dev/docs/mcp\n- name: cli-device-login\n  type: device-code\n  description: hvn auth login opens the browser; approve the code your terminal shows.\n  surface: cli\n  docs: https://heaven.dev/docs/cli/auth\n\
  docs: https://heaven.dev/docs/keys\n"
source_yaml_url: https://artifacts.apis.io/heaven-dev/authentication/heaven-dev-authentication.yml
summary_line: http/oauth2/device-code · 3 schemes
tags:
- Sandbox
- Virtual Machines
- AI Agents
- Code Execution
- MCP
- Developer Tools
- CI/CD
- Cloud Infrastructure
---
