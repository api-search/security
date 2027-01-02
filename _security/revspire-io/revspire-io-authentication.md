---
anonymous_access: false
api_key_in: []
api_specs:
- filename: revspire-io-openapi-generated.yml
  format: yaml
  label: Revspire API
  slug: revspire-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revspire-io/openapi/_ae-authored/revspire-io-openapi-generated.yml
auth_types: []
description: Authentication methods for Revspire MCP as documented.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Revspire Authentication
name_suffix: Authentication
oauth_flows: []
overview: Revspire declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Revspire
provider_slug: revspire-io
scheme_count: 1
schemes:
- authorize_url: https://login.api.revspire.io/oauth/authorize
  evidence: Revspire MCP requires OAuth bearer tokens. Session cookies and basic auth are not supported for production MCP access.
  how_to_obtain: Create a manual OAuth connection in Revspire > Setup > OAuth or use Dynamic Client Registration (DCR) to automatically register the client and obtain client credentials.
  name: Revspire MCP OAuth
  scopes:
  - revspire.agentforce.tools.read
  - revspire.agentforce.tools.write
  - revspire.mcp.tools.read
  - revspire.mcp.tools.write
  token_url: https://login.api.revspire.io/oauth/token
  type: oauth2
slug: revspire-io-authentication
source_filename: revspire-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.revspire.io/resources/academy/mcp-integration/mcp-oauth-setup
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.revspire.io/resources/academy/mcp-integration/mcp-oauth-setup\nsources:\n- https://www.revspire.io/resources/academy/mcp-integration/mcp-oauth-setup\n- https://www.revspire.io/resources/blogs/sales-onboarding-assessment-readiness-gates\n- https://www.revspire.io/resources/academy/getting-started\n- https://www.revspire.io/resources/academy/setup/crm-mailbox-integration\ndescription: Authentication methods for Revspire MCP as documented.\nschemes:\n- type: oauth2\n  name: Revspire MCP OAuth\n  evidence: Revspire MCP requires OAuth bearer tokens. Session cookies and basic auth are not supported for production MCP access.\n  token_url: https://login.api.revspire.io/oauth/token\n  authorize_url: https://login.api.revspire.io/oauth/authorize\n  scopes:\n  - revspire.agentforce.tools.read\n  - revspire.agentforce.tools.write\n  - revspire.mcp.tools.read\n  - revspire.mcp.tools.write\n\
  \  how_to_obtain: Create a manual OAuth connection in Revspire > Setup > OAuth or use Dynamic Client Registration (DCR) to automatically register\n    the client and obtain client credentials.\ndocs: https://www.revspire.io/resources/academy/mcp-integration/mcp-oauth-setup\n"
source_yaml_url: https://artifacts.apis.io/revspire-io/authentication/revspire-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI
- Sales Enablement
- B2B
- Platform
---
