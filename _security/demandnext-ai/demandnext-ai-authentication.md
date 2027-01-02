---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DemandNext Authentication
name_suffix: Authentication
oauth_flows: []
overview: DemandNext declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DemandNext
provider_slug: demandnext-ai
scheme_count: 1
schemes:
- authorizationUrl: https://app.demandnext.ai/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  docs: https://demandnext.ai/privacy
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: DemandNext MCP OAuth
  pkce: S256
  protected_resources:
  - https://app.demandnext.ai/mcp
  - https://app.demandnext.ai/mcp/read
  registrationUrl: https://app.demandnext.ai/oauth/register
  revocation: From the Connections page in workspace settings, under "Your active client authorizations"
  scopes:
  - read
  - act
  tokenUrl: https://app.demandnext.ai/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  token_lifetimes: access tokens last 15 minutes; refresh tokens last 30 days (rotated on each use; replay after a short grace period revokes the connection)
  type: oauth2
slug: demandnext-ai-authentication
source_filename: demandnext-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.demandnext.ai/.well-known/oauth-authorization-server\ndocs: https://demandnext.ai/privacy\nsummary: The DemandNext MCP server is an OAuth 2.1 protected resource (RFC 9728). Access is granted only when a signed-in DemandNext user approves a consent screen; the assistant acts with that user's access and workspace roles/approval requirements still apply. No API keys are documented.\nschemes:\n- name: DemandNext MCP OAuth\n  type: oauth2\n  flow: authorization_code\n  grant_types: [authorization_code, refresh_token]\n  pkce: S256\n  authorizationUrl: https://app.demandnext.ai/oauth/authorize\n  tokenUrl: https://app.demandnext.ai/oauth/token\n  registrationUrl: https://app.demandnext.ai/oauth/register\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [none, client_secret_basic]\n  bearer_methods: [header]\n  scopes: [read, act]\n  protected_resources:\n  - https://app.demandnext.ai/mcp\n\
  \  - https://app.demandnext.ai/mcp/read\n  token_lifetimes: access tokens last 15 minutes; refresh tokens last 30 days (rotated on each use; replay after a short grace period revokes the connection)\n  revocation: From the Connections page in workspace settings, under \"Your active client authorizations\"\n  docs: https://demandnext.ai/privacy\n"
source_yaml_url: https://artifacts.apis.io/demandnext-ai/authentication/demandnext-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- B2B Lead Generation
- Sales Outreach
- LinkedIn Automation
- Email Outreach
- MCP
- OAuth
- Marketing Automation
---
