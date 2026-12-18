---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hudson Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hudson Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hudson Labs
provider_slug: hudson-labs-formerly-bedrock-ai
scheme_count: 1
schemes:
- authorization_endpoint: https://platform.hudson-labs.com/oauth/authorize
  availability: Institutional plans only
  bearer_methods:
  - header
  dynamic_client_registration: true
  evidence: 'MCP setup page: "Under Advanced settings, leave the OAuth client on the detected option, No client ID, register one automatically." Requests "run against your existing Hudson Labs account".'
  flows:
  - authorization_code
  - refresh_token
  - client_credentials
  - urn:ietf:params:oauth:grant-type:jwt-bearer
  issuer: https://platform.hudson-labs.com
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://platform.hudson-labs.com/.well-known/oauth-protected-resource
  registration_endpoint: https://platform.hudson-labs.com/api/oauth/register
  scopes:
  - mcp
  - offline_access
  token_endpoint: https://platform.hudson-labs.com/api/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: hudson-labs-formerly-bedrock-ai-authentication
source_filename: hudson-labs-formerly-bedrock-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://platform.hudson-labs.com/.well-known/oauth-authorization-server\ndocs: https://www.hudson-labs.com/blog/mcp-in-claude\nsurface: Hudson Labs Co-Analyst MCP server (https://platform.hudson-labs.com/api/mcp)\nnote: No public REST API reference exists; the \"MCP connector and API\" is an Institutional-plan feature routed to Book a demo. This profile is read from the provider's published OAuth metadata documents (both HTTP 200 on 2026-12-16) and its MCP setup page. Token/registration endpoints were NOT called.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  - client_credentials\n  - urn:ietf:params:oauth:grant-type:jwt-bearer\n  pkce: S256\n  issuer: https://platform.hudson-labs.com\n  authorization_endpoint: https://platform.hudson-labs.com/oauth/authorize\n  token_endpoint: https://platform.hudson-labs.com/api/oauth/token\n  registration_endpoint: https://platform.hudson-labs.com/api/oauth/register\n\
  \  dynamic_client_registration: true\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  bearer_methods: [header]\n  scopes: [mcp, offline_access]\n  protected_resource_metadata: https://platform.hudson-labs.com/.well-known/oauth-protected-resource\n  evidence: 'MCP setup page: \"Under Advanced settings, leave the OAuth client on the detected option, No client ID, register one automatically.\" Requests \"run against your existing Hudson Labs account\".'\n  availability: Institutional plans only\n"
source_yaml_url: https://artifacts.apis.io/hudson-labs-formerly-bedrock-ai/authentication/hudson-labs-formerly-bedrock-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Financial Research
- Equity Research
- SEC Filings
- Investment Analysis
- Fintech
---
