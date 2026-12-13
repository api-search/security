---
anonymous_access: false
api_key_in: []
api_specs:
- filename: verifiedstate-ai-memory-api-openapi.yml
  format: yaml
  label: VerifiedState Memory API
  slug: verifiedstate-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedstate-ai/openapi/verifiedstate-ai-memory-api-openapi.yml
- filename: verifiedstate-ai-observability-api-openapi.yml
  format: yaml
  label: VerifiedState Observability API
  slug: verifiedstate-ai-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedstate-ai/openapi/verifiedstate-ai-observability-api-openapi.yml
- filename: verifiedstate-ai-verification-api-openapi.yml
  format: yaml
  label: VerifiedState Verification API
  slug: verifiedstate-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedstate-ai/openapi/verifiedstate-ai-verification-api-openapi.yml
auth_types: []
description: Authentication schemes as described on the VerifiedState Claude Code documentation page.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: VerifiedState Authentication
name_suffix: Authentication
oauth_flows: []
overview: VerifiedState declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: VerifiedState
provider_slug: verifiedstate-ai
scheme_count: 2
schemes:
- evidence: Get your API key and start in 30 seconds
  header: Authorization
  how_to_obtain: Click the "Get Free API Key" button on the page.
  location: header
  name: Bearer
  type: http-bearer
- evidence: '--header "X-Namespace-ID: YOUR_NAMESPACE_ID"'
  header: X-Namespace-ID
  how_to_obtain: Provided by the user when configuring the MCP server connection.
  location: header
  name: X-Namespace-ID
  type: apiKey
slug: verifiedstate-ai-authentication
source_filename: verifiedstate-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://verifiedstate.ai/docs/claude-code
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://verifiedstate.ai/docs/claude-code\nsources:\n- https://verifiedstate.ai/docs/claude-code\ndescription: Authentication schemes as described on the VerifiedState Claude Code documentation page.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Get your API key and start in 30 seconds\n  location: header\n  header: Authorization\n  how_to_obtain: Click the \"Get Free API Key\" button on the page.\n- type: apiKey\n  name: X-Namespace-ID\n  evidence: '--header \"X-Namespace-ID: YOUR_NAMESPACE_ID\"'\n  location: header\n  header: X-Namespace-ID\n  how_to_obtain: Provided by the user when configuring the MCP server connection.\ndocs: https://verifiedstate.ai/docs/claude-code\n"
source_yaml_url: https://artifacts.apis.io/verifiedstate-ai/authentication/verifiedstate-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Platform
- State Management
- Agents
- Trusted Data
---
