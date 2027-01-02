---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Purple Cow Authentication
name_suffix: Authentication
oauth_flows: []
overview: Purple Cow declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Purple Cow
provider_slug: pcow-io
scheme_count: 1
schemes:
- applies_to: https://mcp.pcow.io/mcp
  authorization_endpoint: https://api.pcow.io/api/v1/oauth/authorize
  authorization_response_iss_parameter_supported: true
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  issuer: https://api.pcow.io
  name: oauth2
  note: Endpoints read from the published RFC 8414 metadata (GET only); none were called.
  pkce: S256 (required per docs)
  registration_endpoint: https://api.pcow.io/api/v1/oauth/register
  revocation_endpoint: https://api.pcow.io/api/v1/oauth/revoke
  scopes:
  - pcow.profile.read
  - pcow.campaigns.read
  - pcow.creators.read
  - pcow.wallet.summary.read
  - pcow.campaigns.draft.write
  - offline_access
  token_endpoint: https://api.pcow.io/api/v1/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: pcow-io-authentication
source_filename: pcow-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Purple Cow authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.pcow.io/docs/developers\n- https://api.pcow.io/.well-known/oauth-authorization-server\n- https://mcp.pcow.io/.well-known/oauth-protected-resource/mcp\ndocs: https://app.pcow.io/docs/developers\nsummary: The only programmatic surface is the remote MCP connector at https://mcp.pcow.io/mcp, protected by OAuth 2.1 (authorization code + PKCE S256, resource indicators). Clients register via Dynamic\n  Client Registration or a Client ID Metadata Document. Purple Cow states it offers no public API, SDKs or webhooks.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256 (required per docs)\n  issuer: https://api.pcow.io\n  authorization_endpoint: https://api.pcow.io/api/v1/oauth/authorize\n  token_endpoint: https://api.pcow.io/api/v1/oauth/token\n  registration_endpoint: https://api.pcow.io/api/v1/oauth/register\n  revocation_endpoint:\
  \ https://api.pcow.io/api/v1/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  client_id_metadata_document_supported: true\n  dynamic_client_registration: true\n  authorization_response_iss_parameter_supported: true\n  bearer_methods:\n  - header\n  scopes:\n  - pcow.profile.read\n  - pcow.campaigns.read\n  - pcow.creators.read\n  - pcow.wallet.summary.read\n  - pcow.campaigns.draft.write\n  - offline_access\n  applies_to: https://mcp.pcow.io/mcp\n  note: Endpoints read from the published RFC 8414 metadata (GET only); none were called.\nsession:\n  idle_expiry: A connection that is not used for 30 days ends by itself.\n  revocation: 'Disconnecting ends its access at once: its next request is refused.'\n  account_type: For business accounts. Creator accounts cannot connect an AI app yet.\n"
source_yaml_url: https://artifacts.apis.io/pcow-io/authentication/pcow-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Creator Marketing
- UGC
- Influencer Marketing
- Marketplace
- MCP
- Video
- Middle East
---
