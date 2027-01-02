---
anonymous_access: false
api_key_in: []
api_specs:
- filename: traxy-ai-customer-rest-api-openapi.yml
  format: yaml
  label: traxy Customer REST API
  slug: traxy-ai-customer-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-customer-rest-api-openapi.yml
- filename: traxy-ai-lead-requests-api-openapi.yml
  format: yaml
  label: traxy Lead requests API
  slug: traxy-ai-lead-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-lead-requests-api-openapi.yml
- filename: traxy-ai-mcp-api-openapi.yml
  format: yaml
  label: traxy MCP API
  slug: traxy-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-mcp-api-openapi.yml
- filename: traxy-ai-mcp-oauth-api-openapi.yml
  format: yaml
  label: traxy MCP OAuth API
  slug: traxy-ai-mcp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-mcp-oauth-api-openapi.yml
- filename: traxy-ai-ordinal-audience-analytics-api-openapi.yml
  format: yaml
  label: traxy Ordinal Audience Analytics API
  slug: traxy-ai-ordinal-audience-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-ordinal-audience-analytics-api-openapi.yml
auth_types: []
description: Authentication schemes for Traxy
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: traxy Authentication
name_suffix: Authentication
oauth_flows: []
overview: traxy declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: traxy
provider_slug: traxy-ai
scheme_count: 2
schemes:
- evidence: 'Send the workspace API key in the authorization header:'
  header: Authorization
  how_to_obtain: Workspace admins create and revoke keys in Integrations > API.
  location: header
  name: CustomerApiKey
  type: http-bearer
- authorize_url: https://api.traxy.ai/api/v1/mcp/oauth/authorize
  evidence: 'MCP OAuth


    Authorize through the browser flow opened by your client.'
  how_to_obtain: Register a public client via POST https://api.traxy.ai/api/v1/mcp/oauth/register and then start authorization via GET https://api.traxy.ai/api/v1/mcp/oauth/authorize.
  name: MCP OAuth
  scopes:
  - workspace:read
  - leads:read
  - leads:contact_read
  - leads:manage
  - leads:generate
  - analytics:read
  - icp:read
  - watchlist:read
  - content:read
  - integrations:read
  - sync:read
  - audience_analytics:read
  - audience_analytics:request
  - campaigns:send
  - conversations:read
  - leads:contact_enrich
  - icp:manage
  - watchlist:manage
  - integrations:manage
  - integrations:deliver
  - agent:read
  - agent:run
  - campaigns:write
  - post_qualification:manage
  type: oauth2
slug: traxy-ai-authentication
source_filename: traxy-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.traxy.ai/api-reference/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.traxy.ai/api-reference/authentication.md\nsources:\n- https://docs.traxy.ai/api-reference/authentication.md\n- https://docs.traxy.ai/api-reference/customer-rest/get-business-facing-workspace-data-access.md\n- https://docs.traxy.ai/api-reference/mcp-oauth/register-a-public-mcp-oauth-client.md\n- https://docs.traxy.ai/api-reference/mcp-oauth/start-mcp-oauth-authorization.md\ndescription: Authentication schemes for Traxy\nschemes:\n- type: http-bearer\n  name: CustomerApiKey\n  evidence: 'Send the workspace API key in the authorization header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Workspace admins create and revoke keys in Integrations > API.\n- type: oauth2\n  name: MCP OAuth\n  evidence: 'MCP OAuth\n\n\n    Authorize through the browser flow opened by your client.'\n  authorize_url: https://api.traxy.ai/api/v1/mcp/oauth/authorize\n  scopes:\n\
  \  - workspace:read\n  - leads:read\n  - leads:contact_read\n  - leads:manage\n  - leads:generate\n  - analytics:read\n  - icp:read\n  - watchlist:read\n  - content:read\n  - integrations:read\n  - sync:read\n  - audience_analytics:read\n  - audience_analytics:request\n  - campaigns:send\n  - conversations:read\n  - leads:contact_enrich\n  - icp:manage\n  - watchlist:manage\n  - integrations:manage\n  - integrations:deliver\n  - agent:read\n  - agent:run\n  - campaigns:write\n  - post_qualification:manage\n  how_to_obtain: Register a public client via POST https://api.traxy.ai/api/v1/mcp/oauth/register and then start authorization via GET https://api.traxy.ai/api/v1/mcp/oauth/authorize.\ndocs: https://docs.traxy.ai/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/traxy-ai/authentication/traxy-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Sales
- Lead Generation
- B2B
- LinkedIn
- Outbound
- Prospecting
- MCP
- Artificial Intelligence
---
