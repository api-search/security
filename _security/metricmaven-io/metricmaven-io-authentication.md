---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MetricMaven Authentication
name_suffix: Authentication
oauth_flows: []
overview: MetricMaven declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MetricMaven
provider_slug: metricmaven-io
scheme_count: 2
schemes:
- authorization_endpoint: https://app.mavendata.ai/oauth/authorize
  client_id_metadata_document_supported: true
  evidence:
  - https://mcp.mavendata.ai/.well-known/oauth-protected-resource/mcp
  - https://app.mavendata.ai/.well-known/oauth-authorization-server
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://app.mavendata.ai
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://app.mavendata.ai/api/oauth/register
  revocation_endpoint: https://app.mavendata.ai/api/oauth/revoke
  token_endpoint: https://app.mavendata.ai/api/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  type: oauth2
- evidence: https://mavendata.ai/docs/mcp/connect
  header: Authorization
  key_prefix: mvd_live_
  name: apiKey
  scheme: bearer
  type: http
slug: metricmaven-io-authentication
source_filename: metricmaven-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mavendata.ai/docs/mcp/connect\ndocs: https://mavendata.ai/docs/mcp/connect\nsummary: The Maven MCP server uses OAuth authorization code with PKCE (S256), dynamic client registration and client ID metadata documents, discovered via RFC 9728 protected-resource metadata; a Maven API key (mvd_live_ prefix) can be sent as a bearer token by clients without browser sign-in.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce:\n  - S256\n  issuer: https://app.mavendata.ai\n  authorization_endpoint: https://app.mavendata.ai/oauth/authorize\n  token_endpoint: https://app.mavendata.ai/api/oauth/token\n  registration_endpoint: https://app.mavendata.ai/api/oauth/register\n  revocation_endpoint: https://app.mavendata.ai/api/oauth/revoke\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  grant_types:\n  - authorization_code\n  - refresh_token\n\
  \  evidence:\n  - https://mcp.mavendata.ai/.well-known/oauth-protected-resource/mcp\n  - https://app.mavendata.ai/.well-known/oauth-authorization-server\n- name: apiKey\n  type: http\n  scheme: bearer\n  key_prefix: mvd_live_\n  header: Authorization\n  evidence: https://mavendata.ai/docs/mcp/connect\n"
source_yaml_url: https://artifacts.apis.io/metricmaven-io/authentication/metricmaven-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Marketing Analytics
- Attribution
- Conversion Tracking
- Client Reporting
- MCP
- Agencies
---
