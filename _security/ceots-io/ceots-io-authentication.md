---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CEOToolSuite Authentication
name_suffix: Authentication
oauth_flows: []
overview: CEOToolSuite declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CEOToolSuite
provider_slug: ceots-io
scheme_count: 1
schemes:
- authorizationUrl: https://connector.ceots.io/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  description: 'Each person signs in with their own CEOToolSuite account and the connector reaches only what that account can. At sign-in the person chooses how far the assistant may go: look things up only (the default), make changes, publish, or delete. tools/list requires an OAuth bearer token.'
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  issuer: https://connector.ceots.io
  name: CEOToolSuite connector OAuth
  pkce: S256
  protected_resource_metadata: https://connector.ceots.io/.well-known/oauth-protected-resource
  registrationUrl: https://connector.ceots.io/register
  revocationUrl: https://connector.ceots.io/token
  scopes_supported:
  - ceots.write
  sources:
  - https://connector.ceots.io/.well-known/oauth-authorization-server
  - https://connector.ceots.io/llms.txt
  - https://ceotoolsuite.net/connect
  tokenUrl: https://connector.ceots.io/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  - private_key_jwt
  type: oauth2
slug: ceots-io-authentication
source_filename: ceots-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://connector.ceots.io/.well-known/oauth-authorization-server\ndocs: https://ceotoolsuite.net/connect\nsummary:\n  surface: MCP connector (https://connector.ceots.io/mcp); no public REST API contract is published\n  style: OAuth 2.1 authorization code with PKCE, per-user sign-in; \"There is no key to paste.\"\n  note: The authorization server metadata and protected-resource metadata were read with GET from the documented\n    connector host. The authorize, token and register endpoints listed in that metadata were NOT called.\nschemes:\n- name: CEOToolSuite connector OAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  issuer: https://connector.ceots.io\n  authorizationUrl: https://connector.ceots.io/authorize\n  tokenUrl: https://connector.ceots.io/token\n  registrationUrl: https://connector.ceots.io/register\n  revocationUrl: https://connector.ceots.io/token\n  pkce: S256\n  scopes_supported:\n\
  \  - ceots.write\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  - private_key_jwt\n  dynamic_client_registration: true\n  client_id_metadata_document_supported: true\n  bearer_methods:\n  - header\n  protected_resource_metadata: https://connector.ceots.io/.well-known/oauth-protected-resource\n  description: >-\n    Each person signs in with their own CEOToolSuite account and the connector reaches only what that account\n    can. At sign-in the person chooses how far the assistant may go: look things up only (the default), make changes,\n    publish, or delete. tools/list requires an OAuth bearer token.\n  sources:\n  - https://connector.ceots.io/.well-known/oauth-authorization-server\n  - https://connector.ceots.io/llms.txt\n  - https://ceotoolsuite.net/connect\n"
source_yaml_url: https://artifacts.apis.io/ceots-io/authentication/ceots-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Small Business
- Business Operating System
- Websites
- Scheduling
- CRM
- E-Commerce
- MCP
- AI Assistants
---
