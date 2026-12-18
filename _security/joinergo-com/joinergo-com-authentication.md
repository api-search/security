---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ergo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ergo declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ergo
provider_slug: joinergo-com
scheme_count: 2
schemes:
- applies_to: https://api.joinergo.com/api/mcp
  authorization_endpoint: https://auth.joinergo.com/oauth2/authorize
  authorization_server: https://auth.joinergo.com
  authorization_server_metadata: https://auth.joinergo.com/.well-known/oauth-authorization-server
  bearer_methods:
  - header
  description: '"MCP lets an AI client ask Ergo questions and read meeting transcripts as you. There is no API key. You sign in with your Ergo account." The connection is per person and per organization, not an organization-wide key.'
  evidence_status:
    authorization_server_metadata: 200
    protected_resource_metadata: 200
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  name: mcp-oauth
  pkce:
  - S256
  protected_resource_metadata: https://api.joinergo.com/.well-known/oauth-protected-resource
  registration_endpoint: https://auth.joinergo.com/oauth2/register
  scopes_supported:
  - email
  - offline_access
  - openid
  - profile
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- acts_as: one Ergo person (usually the Owner); reads only what that person can see; data set fixed when the key is made
  data_scopes:
  - meetings
  - recordings
  - deal health
  - company health
  - upsells
  description: '"Ergo API keys let your own systems read Ergo data, for example meetings, recordings or deal health scores. You cannot make a key in the Ergo app. Ergo support makes it for you."'
  header: null
  header_note: The help center does not name the header or scheme used to send the key.
  issuance: Requested by the organization Owner from Ergo support; support sends the key "with the API reference" (the API reference is not public).
  lifetime: 90 days by default, up to 365 days
  name: ergo-api-key
  revocation: stops when it expires, when Ergo revokes it, or when its person is removed from Ergo
  type: apiKey
slug: joinergo-com-authentication
source_filename: joinergo-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://support.joinergo.com/articles/6631055248-integrations-mcp-external-agent-tools\ndocs: https://support.joinergo.com/articles/5226333684-ergo-api-keys\nnote: Ergo publishes no OpenAPI. Auth profile read from the help-center articles and the OAuth discovery documents (fetched with GET).\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://api.joinergo.com/api/mcp\n  description: '\"MCP lets an AI client ask Ergo questions and read meeting transcripts as you. There is no API key. You sign in with your Ergo account.\" The connection is per person and per organization, not an organization-wide key.'\n  bearer_methods: [header]\n  protected_resource_metadata: https://api.joinergo.com/.well-known/oauth-protected-resource\n  authorization_server: https://auth.joinergo.com\n  authorization_server_metadata: https://auth.joinergo.com/.well-known/oauth-authorization-server\n  authorization_endpoint: https://auth.joinergo.com/oauth2/authorize\n\
  \  registration_endpoint: https://auth.joinergo.com/oauth2/register\n  grant_types: [authorization_code, refresh_token, 'urn:ietf:params:oauth:grant-type:device_code', 'urn:ietf:params:oauth:grant-type:token-exchange']\n  pkce: [S256]\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  scopes_supported: [email, offline_access, openid, profile]\n  evidence_status: {protected_resource_metadata: 200, authorization_server_metadata: 200}\n- name: ergo-api-key\n  type: apiKey\n  description: '\"Ergo API keys let your own systems read Ergo data, for example meetings, recordings or deal health scores. You cannot make a key in the Ergo app. Ergo support makes it for you.\"'\n  issuance: Requested by the organization Owner from Ergo support; support sends the key \"with the API reference\" (the API reference is not public).\n  lifetime: 90 days by default, up to 365 days\n  data_scopes: [meetings, recordings, deal health, company health, upsells]\n  acts_as: one Ergo\
  \ person (usually the Owner); reads only what that person can see; data set fixed when the key is made\n  revocation: stops when it expires, when Ergo revokes it, or when its person is removed from Ergo\n  header: null\n  header_note: The help center does not name the header or scheme used to send the key.\n"
source_yaml_url: https://artifacts.apis.io/joinergo-com/authentication/joinergo-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Sales
- Revenue Intelligence
- Artificial Intelligence
- CRM
- Conversation Intelligence
- Sales Coaching
- Forecasting
---
