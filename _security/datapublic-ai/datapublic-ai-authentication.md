---
anonymous_access: false
api_key_in: []
api_specs:
- filename: datapublic-ai-openapi.yml
  format: yaml
  label: DataPublic API
  slug: datapublic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datapublic-ai/openapi/datapublic-ai-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: DataPublic Authentication
name_suffix: Authentication
oauth_flows: []
overview: DataPublic declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: DataPublic
provider_slug: datapublic-ai
scheme_count: 2
schemes:
- description: 'API key created from the account (requires an API plan or trial), sent as Authorization: Bearer dp_…'
  key_prefix: dp_
  scheme: bearer
  type: http
- description: OAuth 2.1 authorization code with PKCE for the MCP server; read-only account access, revocable from the account.
  discovery: https://api.datapublic.ai/.well-known/oauth-authorization-server
  flow: authorizationCode
  pkce: true
  type: oauth2
slug: datapublic-ai-authentication
source_filename: datapublic-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: DataPublic authentication\ngenerated: '2026-12-18'\nmethod: searched\nsource: https://datapublic.ai/api\ndocs: https://datapublic.ai/api\nschemes:\n- type: http\n  scheme: bearer\n  description: 'API key created from the account (requires an API plan or trial),\n    sent as Authorization: Bearer dp_…'\n  key_prefix: dp_\n- type: oauth2\n  flow: authorizationCode\n  pkce: true\n  description: OAuth 2.1 authorization code with PKCE for the MCP server; read-only\n    account access, revocable from the account.\n  discovery: https://api.datapublic.ai/.well-known/oauth-authorization-server\nanonymous: 'Without a key: company records and search only, 50 calls per day per address.'\n"
source_yaml_url: https://artifacts.apis.io/datapublic-ai/authentication/datapublic-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company Data
- France
- Open Data
- Business Registry
- Legal
- Public Procurement
- MCP
- Financial Statements
---
