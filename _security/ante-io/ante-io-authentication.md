---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ante Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ante declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ante
provider_slug: ante-io
scheme_count: 2
schemes:
- applies_to: https://mcp.ante.io/mcp
  authorization_url: https://auth.ante.io/oauth/authorize
  client_id_metadata_document_supported: true
  evidence: https://auth.ante.io/.well-known/oauth-authorization-server/oauth
  flow: authorizationCode
  name: Ante OAuth (MCP)
  pkce: S256
  registration_url: https://auth.ante.io/oauth/register
  revocation_url: https://auth.ante.io/oauth/revoke
  scopes:
  - ante
  token_endpoint_auth_methods:
  - none
  token_url: https://auth.ante.io/oauth/token
  type: oauth2
- evidence: https://ante.io/integrations
  name: Personal access token (REST API)
  note: Named only on https://ante.io/integrations ("Read and write Ante content with personal access tokens."); header format and base URL are not publicly documented.
  scheme: bearer
  type: http
slug: ante-io-authentication
source_filename: ante-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://ante.io/guides/connect-your-ai\ndocs: https://ante.io/guides/connect-your-ai\nsummary: The documented agent surface (the MCP server) uses OAuth 2.1 authorization code with PKCE in the browser, with no API key or client secret. The integrations page also names a REST API authenticated with personal access tokens and OAuth apps using OAuth 2.0 and PKCE, but no public reference for them was found.\nschemes:\n  - name: Ante OAuth (MCP)\n    type: oauth2\n    flow: authorizationCode\n    pkce: S256\n    authorization_url: https://auth.ante.io/oauth/authorize\n    token_url: https://auth.ante.io/oauth/token\n    registration_url: https://auth.ante.io/oauth/register\n    revocation_url: https://auth.ante.io/oauth/revoke\n    token_endpoint_auth_methods: [none]\n    client_id_metadata_document_supported: true\n    scopes: [ante]\n    applies_to: https://mcp.ante.io/mcp\n    evidence: https://auth.ante.io/.well-known/oauth-authorization-server/oauth\n\
  \  - name: Personal access token (REST API)\n    type: http\n    scheme: bearer\n    note: 'Named only on https://ante.io/integrations (\"Read and write Ante content with personal access tokens.\"); header format and base URL are not publicly documented.'\n    evidence: https://ante.io/integrations\n"
source_yaml_url: https://artifacts.apis.io/ante-io/authentication/ante-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Knowledge Base
- Wiki
- Collaboration
- Documentation
- MCP
- Artificial Intelligence
- Confluence Alternative
---
