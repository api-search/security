---
anonymous_access: true
api_key_in: []
api_specs:
- filename: graphide-public-api-openapi.yml
  format: yaml
  label: Graphide Public API
  slug: graphide-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graphide/openapi/graphide-public-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Graphide Authentication
name_suffix: Authentication
oauth_flows: []
overview: Graphide declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Graphide
provider_slug: graphide
scheme_count: 4
schemes:
- applies_to: https://api.graphide.com/public/v1/ci/estimate (GET getCIEstimateSpec, POST estimateCI) and https://mcp.graphide.com/public
  description: The OpenAPI declares no securitySchemes; docs describe the estimator API and public MCP as unauthenticated ("no account required").
  name: none (public estimator)
  source: https://graphide.com/pricing.md
  type: none
- applies_to: https://mcp.graphide.com
  description: '"The first time your agent uses Graphide, your browser opens: sign in and press Allow." Flow details (scopes, endpoints) are not documented.'
  name: hosted MCP browser sign-in
  source: https://graphide.com/docs/mcp/
  type: oauth2
- applies_to: gr CLI
  description: gr login opens a browser; gr login --no-browser prints a URL to open on any device.
  name: gr CLI browser sign-in
  source: https://graphide.com/docs/results/
  type: interactive
- description: Sign in runs through Supabase (GitHub, Google, Microsoft, or email) with Cloudflare Turnstile on sign up.
  name: account sign-in (dashboard)
  source: https://graphide.com/docs/security/
  type: interactive
slug: graphide-authentication
source_filename: graphide-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://graphide.com/llms-full.txt\ndocs: https://graphide.com/docs/mcp/\nname: Graphide authentication\nschemes:\n- name: none (public estimator)\n  type: none\n  applies_to: https://api.graphide.com/public/v1/ci/estimate (GET getCIEstimateSpec, POST estimateCI) and https://mcp.graphide.com/public\n  description: The OpenAPI declares no securitySchemes; docs describe the estimator API and public MCP as unauthenticated (\"no account required\").\n  source: https://graphide.com/pricing.md\n- name: hosted MCP browser sign-in\n  type: oauth2\n  applies_to: https://mcp.graphide.com\n  description: \"\\\"The first time your agent uses Graphide, your browser opens: sign in and press Allow.\\\" Flow details (scopes, endpoints) are not documented.\"\n  source: https://graphide.com/docs/mcp/\n- name: gr CLI browser sign-in\n  type: interactive\n  applies_to: gr CLI\n  description: gr login opens a browser; gr login --no-browser prints\
  \ a URL to open on any device.\n  source: https://graphide.com/docs/results/\n- name: account sign-in (dashboard)\n  type: interactive\n  description: Sign in runs through Supabase (GitHub, Google, Microsoft, or email) with Cloudflare Turnstile on sign up.\n  source: https://graphide.com/docs/security/\nnote: No API keys or programmatic tokens are documented for any surface.\n"
source_yaml_url: https://artifacts.apis.io/graphide/authentication/graphide-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Continuous Integration
- GitHub Actions
- CI Runners
- Developer Tools
- Build Acceleration
- Y Combinator
---
