---
anonymous_access: false
api_key_in: []
api_specs:
- filename: borean-dev-openapi-generated.yml
  format: yaml
  label: Borea Governance Plane API
  slug: borea-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/borean-dev/openapi/_ae-authored/borean-dev-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Borea DevSecOps Authentication
name_suffix: Authentication
oauth_flows: []
overview: Borea DevSecOps declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: Borea DevSecOps
provider_slug: borean-dev
scheme_count: 6
schemes:
- description: 'Use Authorization: Bearer with a workspace key. POST /api/org creates a free workspace and returns the key once; POST /api/workspace/rotate invalidates the previous key.'
  name: workspace-key
  scheme: bearer
  type: http
- description: POST /api/actors issues a personal key (requester or reviewer role); rotating the workspace key revokes personal keys.
  name: personal-key
  scheme: bearer
  type: http
- description: A trusted gateway can POST /api/auth/session with email for a 15-minute Bearer token.
  name: session-token
  scheme: bearer
  type: http
- description: POST /api/auth/oidc with a GitHub Actions jwt and orgSlug for a 15-minute Bearer token; default issuer https://token.actions.githubusercontent.com, audience borea-governance.
  name: github-actions-oidc
  type: openIdConnect
- description: SCIM 2.0 provisioning token via POST /api/scim/token (90 days).
  name: scim-token
  scheme: bearer
  type: http
- description: POST /api/evidence/links returns a link or Bearer token permitting only GET /api/evidence/bundle for one period and framework (max seven days).
  name: evidence-link
  scheme: bearer
  type: http
slug: borean-dev-authentication
source_filename: borean-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://governance.borean.dev/llms.txt\ndocs: https://borean.dev/docs/governance/\nschemes:\n- name: workspace-key\n  type: http\n  scheme: bearer\n  description: 'Use Authorization: Bearer with a workspace key. POST /api/org creates a free workspace and returns the key once; POST /api/workspace/rotate invalidates the previous key.'\n- name: personal-key\n  type: http\n  scheme: bearer\n  description: POST /api/actors issues a personal key (requester or reviewer role); rotating the workspace key revokes personal keys.\n- name: session-token\n  type: http\n  scheme: bearer\n  description: A trusted gateway can POST /api/auth/session with email for a 15-minute Bearer token.\n- name: github-actions-oidc\n  type: openIdConnect\n  description: POST /api/auth/oidc with a GitHub Actions jwt and orgSlug for a 15-minute Bearer token; default issuer https://token.actions.githubusercontent.com, audience borea-governance.\n- name: scim-token\n\
  \  type: http\n  scheme: bearer\n  description: SCIM 2.0 provisioning token via POST /api/scim/token (90 days).\n- name: evidence-link\n  type: http\n  scheme: bearer\n  description: POST /api/evidence/links returns a link or Bearer token permitting only GET /api/evidence/bundle for one period and framework (max seven days).\nsummary: Governance Plane API uses Bearer tokens; the local CLI and MCP server need no authentication.\n"
source_yaml_url: https://artifacts.apis.io/borean-dev/authentication/borean-dev-authentication.yml
summary_line: 6 schemes
tags:
- Company
- DevSecOps
- Security
- MCP
- AI Agents
- Compliance
- Static Analysis
- Governance
- CLI
---
