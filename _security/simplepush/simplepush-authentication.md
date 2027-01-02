---
anonymous_access: false
api_key_in: []
api_specs:
- filename: simplepush-openapi-generated.yml
  format: yaml
  label: Simplepush API
  slug: simplepush-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplepush/openapi/_ae-authored/simplepush-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Simplepush Authentication
name_suffix: Authentication
oauth_flows: []
overview: Simplepush declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Simplepush
provider_slug: simplepush
scheme_count: 4
schemes:
- description: Personal API token from the app settings (API Token screen). There are no anonymous sends.
  header: API-Token
  in: header
  name: apiToken
  type: apiKey
- description: Organization API key for organization sends (Member, Broadcast).
  header: Api-Key
  in: header
  name: apiKey
  type: apiKey
- description: OAuth 2.0 for the hosted MCP connector; authorization server https://api.simplepu.sh.
  dynamic_client_registration: https://api.simplepu.sh/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://api.simplepu.sh/oauth/authorize
      pkce: S256
      scopes:
      - send
      - read
      - files:read
      - org:admin
      tokenUrl: https://api.simplepu.sh/oauth/token
  metadata: https://api.simplepu.sh/.well-known/oauth-authorization-server
  name: oauth2
  type: oauth2
- description: Required in addition to a credential when the topic is write-protected.
  header: Topic-Auth-Token
  in: header
  name: topicAuthToken
  type: apiKey
slug: simplepush-authentication
source_filename: simplepush-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Simplepush authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://developer.simplepu.sh/guide/curl\ndocs: https://developer.simplepu.sh/guide/curl\nschemes:\n- name: apiToken\n  type: apiKey\n  in: header\n  header: API-Token\n  description: Personal API token from the app settings (API Token screen). There are no anonymous sends.\n- name: apiKey\n  type: apiKey\n  in: header\n  header: Api-Key\n  description: Organization API key for organization sends (Member, Broadcast).\n- name: oauth2\n  type: oauth2\n  description: OAuth 2.0 for the hosted MCP connector; authorization server https://api.simplepu.sh.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.simplepu.sh/oauth/authorize\n      tokenUrl: https://api.simplepu.sh/oauth/token\n      pkce: S256\n      scopes:\n      - send\n      - read\n      - files:read\n      - org:admin\n  metadata: https://api.simplepu.sh/.well-known/oauth-authorization-server\n  dynamic_client_registration:\
  \ https://api.simplepu.sh/oauth/register\n- name: topicAuthToken\n  type: apiKey\n  in: header\n  header: Topic-Auth-Token\n  description: Required in addition to a credential when the topic is write-protected.\n"
source_yaml_url: https://artifacts.apis.io/simplepush/authentication/simplepush-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Push Notifications
- Mobile
- Field Service Management
- Task
- Workflow Automation
- MCP
- Messaging
---
