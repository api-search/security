---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nasiko-openapi-generated.yml
  format: yaml
  label: Nasiko API
  slug: nasiko-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nasiko/openapi/_ae-authored/nasiko-openapi-generated.yml
auth_types: []
description: Authentication schemes for Nasiko API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nasiko Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nasiko declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Nasiko
provider_slug: nasiko
scheme_count: 1
schemes:
- evidence: Session JWT. After `nasiko auth login`, print it with `jq -r '.clusters[.active].token' ~/.nasiko/config.json`. API keys aren't supported.
  header: Authorization
  location: header
  name: bearer_auth
  type: http-bearer
slug: nasiko-authentication
source_filename: nasiko-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.nasiko.com/api-reference/mcp/start-the-oauth-21-flow.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.nasiko.com/api-reference/mcp/start-the-oauth-21-flow.md\nsources:\n- https://docs.nasiko.com/api-reference/mcp/start-the-oauth-21-flow.md\n- https://docs.nasiko.com/api-reference/mcp/get-a-connectors-oauth-token-status.md\n- https://docs.nasiko.com/reference/cli/mcp\n- https://docs.nasiko.com/api-reference/agents/issue-an-agent-identity-token.md\ndescription: Authentication schemes for Nasiko API\nschemes:\n- type: http-bearer\n  name: bearer_auth\n  evidence: Session JWT. After `nasiko auth login`, print it with `jq -r '.clusters[.active].token' ~/.nasiko/config.json`. API keys aren't supported.\n  location: header\n  header: Authorization\ndocs: https://docs.nasiko.com/api-reference/mcp/start-the-oauth-21-flow.md\n"
source_yaml_url: https://artifacts.apis.io/nasiko/authentication/nasiko-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Runtime
- Governance
- Analytics
- Enterprise
---
