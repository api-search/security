---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Logistify AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Logistify AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Logistify AI
provider_slug: logistify-ai
scheme_count: 2
schemes:
- applies_to: https://mcp.logistify.ai/quickbooks-desktop/mcp
  authorization_server: https://merciful-editorial-0626.customers.stytch.com
  bearer_methods:
  - header
  evidence: 'GET https://mcp.logistify.ai/quickbooks-desktop/mcp returned 401 with header WWW-Authenticate: Bearer error="invalid_token", error_description="Authentication required", resource_metadata="https://mcp.logistify.ai/.well-known/oauth-protected-resource/quickbooks-desktop/mcp". The metadata document returned 200 (RFC 9728).'
  name: oauth2
  resource_metadata: https://mcp.logistify.ai/.well-known/oauth-protected-resource/quickbooks-desktop/mcp
  scopes:
  - quickbooks.read
  - quickbooks.write
  - offline_access
  type: oauth2
- applies_to: https://mcp.logistify.ai/unleashed/mcp
  authorization_server: https://merciful-editorial-0626.customers.stytch.com
  bearer_methods:
  - header
  name: oauth2-unleashed
  resource_metadata: https://mcp.logistify.ai/.well-known/oauth-protected-resource/unleashed/mcp
  scopes:
  - unleashed.read
  - unleashed.write
  - offline_access
  type: oauth2
slug: logistify-ai-authentication
source_filename: logistify-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.logistify.ai/.well-known/oauth-protected-resource/quickbooks-desktop/mcp\n- https://mcp.logistify.ai/.well-known/oauth-protected-resource/unleashed/mcp\n- https://logistify.ai/plugins/quickbooks-desktop/\ndocs: https://logistify.ai/plugins/quickbooks-desktop/\nschemes:\n- name: oauth2\n  type: oauth2\n  bearer_methods: [header]\n  authorization_server: https://merciful-editorial-0626.customers.stytch.com\n  resource_metadata: https://mcp.logistify.ai/.well-known/oauth-protected-resource/quickbooks-desktop/mcp\n  scopes: [quickbooks.read, quickbooks.write, offline_access]\n  applies_to: https://mcp.logistify.ai/quickbooks-desktop/mcp\n  evidence: 'GET https://mcp.logistify.ai/quickbooks-desktop/mcp returned 401 with header WWW-Authenticate: Bearer error=\"invalid_token\", error_description=\"Authentication required\", resource_metadata=\"https://mcp.logistify.ai/.well-known/oauth-protected-resource/quickbooks-desktop/mcp\"\
  . The metadata document returned 200 (RFC 9728).'\n- name: oauth2-unleashed\n  type: oauth2\n  bearer_methods: [header]\n  authorization_server: https://merciful-editorial-0626.customers.stytch.com\n  resource_metadata: https://mcp.logistify.ai/.well-known/oauth-protected-resource/unleashed/mcp\n  scopes: [unleashed.read, unleashed.write, offline_access]\n  applies_to: https://mcp.logistify.ai/unleashed/mcp\nuser_flow: People sign in with their Logistify login and choose one company. A company admin first turns on Assistant Connectors under Settings, Features. Changes need \"Allow changes\" ticked at connect time (unticked by default). Only the Admin or Customer Success Manager role in Logistify can connect for now.\nnote: The authorization server is a Stytch-hosted tenant named in the provider's own protected-resource metadata. Its endpoints were not called (probe safety). GET on the bare /.well-known/oauth-protected-resource and /.well-known/oauth-authorization-server on mcp.logistify.ai\
  \ returned 404.\n"
source_yaml_url: https://artifacts.apis.io/logistify-ai/authentication/logistify-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Supply Chain
- QuickBooks Desktop
- Accounting
- MCP
- AI Agents
- Order Management
- ERP
---
