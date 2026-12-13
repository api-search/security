---
anonymous_access: false
api_key_in: []
api_specs:
- filename: agentweb-agent-traffic-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. Agent Traffic API
  slug: agentweb-agent-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-agent-traffic-api-openapi.yml
- filename: agentweb-billing-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. Billing API
  slug: agentweb-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-billing-api-openapi.yml
- filename: agentweb-discovery-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. Discovery API
  slug: agentweb-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-discovery-api-openapi.yml
- filename: agentweb-mcp-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. MCP API
  slug: agentweb-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-mcp-api-openapi.yml
- filename: agentweb-onboarding-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. Onboarding API
  slug: agentweb-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-onboarding-api-openapi.yml
- filename: agentweb-policy-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. Policy API
  slug: agentweb-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-policy-api-openapi.yml
- filename: agentweb-runtime-api-openapi.yml
  format: yaml
  label: Agent Web Labs, Inc. Runtime API
  slug: agentweb-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentweb/openapi/agentweb-runtime-api-openapi.yml
auth_types: []
description: Authentication methods for AgentWeb API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Agent Web Labs, Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agent Web Labs, Inc. declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Agent Web Labs, Inc.
provider_slug: agentweb
scheme_count: 1
schemes:
- authorize_url: https://agentweb.us/agent/identity?user_code=BLWL-BDBN
  evidence: 'Authorization: Bearer aw_<key>'
  header: Authorization
  how_to_obtain: Call agentweb_start_claim_link_signup to get a device_code, have the user complete the verification_uri_complete flow, then poll agentweb_poll_claim_link_signup to receive the API key.
  location: header
  name: Authorization
  token_url: https://mcp.agentweb.us/oauth2/token
  type: http-bearer
slug: agentweb-authentication
source_filename: agentweb-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.agentweb.us/agent-auth
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.agentweb.us/agent-auth\nsources:\n- https://docs.agentweb.us/agent-auth\n- https://www.agentweb.us/for/\n- https://docs.agentweb.us/quickstart\ndescription: Authentication methods for AgentWeb API\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Authorization: Bearer aw_<key>'\n  location: header\n  header: Authorization\n  token_url: https://mcp.agentweb.us/oauth2/token\n  authorize_url: https://agentweb.us/agent/identity?user_code=BLWL-BDBN\n  how_to_obtain: Call agentweb_start_claim_link_signup to get a device_code, have the user complete the verification_uri_complete flow, then poll\n    agentweb_poll_claim_link_signup to receive the API key.\ndocs: https://docs.agentweb.us/agent-auth\n"
source_yaml_url: https://artifacts.apis.io/agentweb/authentication/agentweb-authentication.yml
summary_line: 1 scheme
tags:
- Browser Automation
- AI Agent Tools
- MCP API
- Signed‑in Site Actions
- Task Execution
- Developer Platform
---
