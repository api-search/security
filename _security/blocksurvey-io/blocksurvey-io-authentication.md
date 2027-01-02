---
anonymous_access: false
api_key_in: []
api_specs:
- filename: blocksurvey-io-contact-api-openapi.yml
  format: yaml
  label: BlockSurvey Contact API
  slug: blocksurvey-io-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-contact-api-openapi.yml
- filename: blocksurvey-io-contacts-api-openapi.yml
  format: yaml
  label: BlockSurvey Contacts API
  slug: blocksurvey-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-contacts-api-openapi.yml
- filename: blocksurvey-io-hooks-api-openapi.yml
  format: yaml
  label: BlockSurvey Hooks API
  slug: blocksurvey-io-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-hooks-api-openapi.yml
- filename: blocksurvey-io-lists-api-openapi.yml
  format: yaml
  label: BlockSurvey Lists API
  slug: blocksurvey-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-lists-api-openapi.yml
- filename: blocksurvey-io-me-api-openapi.yml
  format: yaml
  label: BlockSurvey Me API
  slug: blocksurvey-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-me-api-openapi.yml
- filename: blocksurvey-io-oauth-api-openapi.yml
  format: yaml
  label: BlockSurvey OAuth API
  slug: blocksurvey-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-oauth-api-openapi.yml
- filename: blocksurvey-io-responses-api-openapi.yml
  format: yaml
  label: BlockSurvey Responses API
  slug: blocksurvey-io-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-responses-api-openapi.yml
- filename: blocksurvey-io-survey-api-openapi.yml
  format: yaml
  label: BlockSurvey Survey API
  slug: blocksurvey-io-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-survey-api-openapi.yml
- filename: blocksurvey-io-surveys-api-openapi.yml
  format: yaml
  label: BlockSurvey Surveys API
  slug: blocksurvey-io-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-surveys-api-openapi.yml
- filename: blocksurvey-io-workspaces-api-openapi.yml
  format: yaml
  label: BlockSurvey Workspaces API
  slug: blocksurvey-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocksurvey-io/openapi/blocksurvey-io-workspaces-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: BlockSurvey Authentication
name_suffix: Authentication
oauth_flows: []
overview: BlockSurvey declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: BlockSurvey
provider_slug: blocksurvey-io
scheme_count: 3
schemes:
- docs: https://documents.blocksurvey.io/authentication
  format: 'Authorization: Bearer user_api_token'
  header: Authorization
  name: apiKeyBearer
  note: The key is displayed only once; regenerate it if lost. The docs page calls this "OAuth 2.0 authentication method" but the mechanism documented is a static API key sent as a Bearer token.
  obtain: Settings → Organization Settings → Configuration & API Configuration → Generate New API Key
  scheme: bearer
  surface: BlockSurvey REST API
  type: http
- access_token_lifetime: Access tokens last 2 hours.
  authorization_code_lifetime: valid for 5 minutes
  docs: https://help.blocksurvey.io/en/articles/17312553-blocksurvey-integrations-api-zapier-make-n8n
  flows:
    authorizationCode:
      authorizationUrl: https://blocksurvey.io/{platform}/authorize
      refreshUrl: https://webservice.blocksurvey.io/{platform}/oauth/token
      scopes: {}
      tokenUrl: https://webservice.blocksurvey.io/{platform}/oauth/token
  name: integrationsOAuth
  pkce: S256 (n8n, public client, no client secret)
  revocation: Users can disconnect an integration at any time in BlockSurvey under Settings → Integrations, which revokes its tokens.
  surface: BlockSurvey Integrations API
  type: oauth2
- dynamic_client_registration: https://mcp.blocksurvey.io/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.blocksurvey.io/authorize
      scopes: {}
      tokenUrl: https://mcp.blocksurvey.io/token
  metadata: https://mcp.blocksurvey.io/.well-known/oauth-authorization-server
  name: mcpOAuth
  pkce: S256
  protected_resource: https://mcp.blocksurvey.io/.well-known/oauth-protected-resource/mcp
  surface: BlockSurvey MCP Server
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: blocksurvey-io-authentication
source_filename: blocksurvey-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://documents.blocksurvey.io/authentication\n- https://help.blocksurvey.io/en/articles/17312553-blocksurvey-integrations-api-zapier-make-n8n\n- https://mcp.blocksurvey.io/.well-known/oauth-authorization-server\ndocs: https://documents.blocksurvey.io/authentication\nsummary: 'Three surfaces, three auth models: the REST API (api3.blocksurvey.io) takes an API key as a Bearer token; the Integrations API used by Zapier, Make and n8n uses OAuth 2.0 authorization code (PKCE S256 for n8n) with 2-hour access tokens and refresh tokens; the remote MCP server uses OAuth 2.0 with dynamic client registration and PKCE.'\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  surface: BlockSurvey REST API\n  header: Authorization\n  format: 'Authorization: Bearer user_api_token'\n  obtain: Settings → Organization Settings → Configuration & API Configuration → Generate New API Key\n  note: The key is displayed only once; regenerate\
  \ it if lost. The docs page calls this \"OAuth 2.0 authentication method\" but the mechanism documented is a static API key sent as a Bearer token.\n  docs: https://documents.blocksurvey.io/authentication\n- name: integrationsOAuth\n  type: oauth2\n  surface: BlockSurvey Integrations API\n  flows:\n    authorizationCode:\n      authorizationUrl: https://blocksurvey.io/{platform}/authorize\n      tokenUrl: https://webservice.blocksurvey.io/{platform}/oauth/token\n      refreshUrl: https://webservice.blocksurvey.io/{platform}/oauth/token\n      scopes: {}\n  pkce: S256 (n8n, public client, no client secret)\n  access_token_lifetime: Access tokens last 2 hours.\n  authorization_code_lifetime: valid for 5 minutes\n  revocation: Users can disconnect an integration at any time in BlockSurvey under Settings → Integrations, which revokes its tokens.\n  docs: https://help.blocksurvey.io/en/articles/17312553-blocksurvey-integrations-api-zapier-make-n8n\n- name: mcpOAuth\n  type: oauth2\n  surface:\
  \ BlockSurvey MCP Server\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.blocksurvey.io/authorize\n      tokenUrl: https://mcp.blocksurvey.io/token\n      scopes: {}\n  pkce: S256\n  dynamic_client_registration: https://mcp.blocksurvey.io/register\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  metadata: https://mcp.blocksurvey.io/.well-known/oauth-authorization-server\n  protected_resource: https://mcp.blocksurvey.io/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/blocksurvey-io/authentication/blocksurvey-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Surveys
- Forms
- Encryption
- Privacy
- Market Research
- MCP
- Webhook
- Artificial Intelligence
---
