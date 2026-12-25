---
anonymous_access: false
api_key_in: []
api_specs:
- filename: warpbuild-v1-runner-images-api-openapi.yml
  format: yaml
  label: WarpBuild v1 Runner Images API
  slug: warpbuild-v1-runner-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpbuild/openapi/warpbuild-v1-runner-images-api-openapi.yml
- filename: warpbuild-v1-runners-api-openapi.yml
  format: yaml
  label: WarpBuild v1 Runners API
  slug: warpbuild-v1-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpbuild/openapi/warpbuild-v1-runners-api-openapi.yml
- filename: warpbuild-v1-stacks-api-openapi.yml
  format: yaml
  label: WarpBuild v1 Stacks API
  slug: warpbuild-v1-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpbuild/openapi/warpbuild-v1-stacks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: WarpBuild Authentication
name_suffix: Authentication
oauth_flows: []
overview: WarpBuild declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: WarpBuild
provider_slug: warpbuild
scheme_count: 3
schemes:
- description: Create an API key (a `wkey-…`) with the `ci` scope from your dashboard, then send it as a Bearer token.
  format: 'Authorization: Bearer wkey-…'
  header: Authorization
  in: header
  issuance: https://app.warpbuild.com/settings/api-keys
  key_prefix: wkey-
  key_scopes:
  - CI
  - Cache
  - Helios
  key_scopes_note: API Keys can be scoped to combinations of WarpBuild products. The key is shown only once at creation; name and scopes can be edited later.
  name: APIKeyAuth
  scheme: bearer
  source: https://www.warpbuild.com/docs/ci/api-keys
  type: http
- description: The sandbox data plane (ConnectRPC agent at the sandbox endpoint) takes the sandbox's control_token, returned by GET /sandboxes/:name. It changes on every resume.
  header: X-Access-Token
  in: header
  name: SandboxControlToken
  source: https://www.warpbuild.com/docs/ci/sandboxes
  type: apiKey
- description: MCP clients that support OAuth can connect to https://mcp.warpbuild.com/mcp without an API key. You sign in, choose a workspace and approve the client. Connected apps can be disconnected from the API keys page. No OAuth scopes are documented.
  name: MCP OAuth
  source: https://www.warpbuild.com/docs/ci/mcp
  type: oauth2
slug: warpbuild-authentication
source_filename: warpbuild-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.warpbuild.com/docs/api\ndocs: https://www.warpbuild.com/docs/ci/api-keys\nname: WarpBuild authentication\nnote: The saved Swagger 2.0 spec references JWTKeyAuth and APIKeyAuth in operation security but declares no securityDefinitions, so derive-authentication.py produced no profile. This file comes from the docs.\nschemes:\n- name: APIKeyAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer wkey-…'\n  key_prefix: wkey-\n  description: Create an API key (a `wkey-…`) with the `ci` scope from your dashboard, then send it as a Bearer token.\n  issuance: https://app.warpbuild.com/settings/api-keys\n  key_scopes: [CI, Cache, Helios]\n  key_scopes_note: API Keys can be scoped to combinations of WarpBuild products. The key is shown only once at creation; name and scopes can be edited later.\n  source: https://www.warpbuild.com/docs/ci/api-keys\n- name: SandboxControlToken\n\
  \  type: apiKey\n  in: header\n  header: X-Access-Token\n  description: The sandbox data plane (ConnectRPC agent at the sandbox endpoint) takes the sandbox's control_token, returned by GET /sandboxes/:name. It changes on every resume.\n  source: https://www.warpbuild.com/docs/ci/sandboxes\n- name: MCP OAuth\n  type: oauth2\n  description: MCP clients that support OAuth can connect to https://mcp.warpbuild.com/mcp without an API key. You sign in, choose a workspace and approve the client. Connected apps can be disconnected from the API keys page. No OAuth scopes are documented.\n  source: https://www.warpbuild.com/docs/ci/mcp\nenv_vars:\n- name: WARPBUILD_API_KEY\n  used_by: Terraform provider\n  source: https://www.warpbuild.com/docs/ci/api-keys/terraform\n- name: WB_TOKEN\n  used_by: wb CLI\n  source: https://www.warpbuild.com/docs/ci/sandboxes\n"
source_yaml_url: https://artifacts.apis.io/warpbuild/authentication/warpbuild-authentication.yml
summary_line: 3 schemes
tags:
- Company
- CI/CD
- GitHub Actions
- Build Runners
- Developer Tools
- DevOps
- Docker
- Cloud Infrastructure
- Caching
---
