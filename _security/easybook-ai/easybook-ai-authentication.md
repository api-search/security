---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: EasyBook AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: EasyBook AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: EasyBook AI
provider_slug: easybook-ai
scheme_count: 2
schemes:
- applies_to:
  - https://mcp.easybook.ai/mcp
  - https://mcp.easybook.ai/business/mcp
  authorization_endpoint: https://auth.easybook.ai/oauth2/authorize
  bearer_methods:
  - header
  grant_types:
  - authorization_code
  - client_credentials
  - refresh_token
  - urn:ietf:params:oauth:grant-type:token-exchange
  issuer: https://auth.easybook.ai
  pkce:
  - S256
  registration_endpoint: https://auth.easybook.ai/oauth2/register
  token_endpoint: https://auth.easybook.ai/oauth2/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  - none
  type: oauth2
- openIdConnectUrl: https://auth.easybook.ai/.well-known/openid-configuration
  type: openIdConnect
slug: easybook-ai-authentication
source_filename: easybook-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://auth.easybook.ai/.well-known/oauth-authorization-server\n- https://auth.easybook.ai/.well-known/openid-configuration\n- https://mcp.easybook.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.easybook.ai/assistants/getting-started/claude\nschemes:\n- type: oauth2\n  issuer: https://auth.easybook.ai\n  authorization_endpoint: https://auth.easybook.ai/oauth2/authorize\n  token_endpoint: https://auth.easybook.ai/oauth2/token\n  registration_endpoint: https://auth.easybook.ai/oauth2/register\n  grant_types:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - private_key_jwt\n  - none\n  bearer_methods:\n  - header\n  applies_to:\n  - https://mcp.easybook.ai/mcp\n  - https://mcp.easybook.ai/business/mcp\n- type: openIdConnect\n  openIdConnectUrl:\
  \ https://auth.easybook.ai/.well-known/openid-configuration\nsummary: MCP connectors use OAuth 2.x bearer tokens issued by auth.easybook.ai (RFC 9728 protected-resource metadata, RFC 8414 server metadata, dynamic client registration, PKCE S256). The consumer connector allows anonymous search and prompts for EasyBook Account sign-in when a request needs the account; the business connector requires sign-in when added.\n"
source_yaml_url: https://artifacts.apis.io/easybook-ai/authentication/easybook-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Appointment Booking
- Scheduling
- Beauty and Wellness
- MCP
- OAuth
- Albania
---
