---
anonymous_access: false
api_key_in: []
api_specs:
- filename: proxus-io-openapi-generated.yml
  format: yaml
  label: Proxus Hub REST API
  slug: proxus-hub-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxus-io/openapi/_ae-authored/proxus-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Proxus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Proxus declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Proxus
provider_slug: proxus-io
scheme_count: 4
schemes:
- description: 'Token returned as plain text by POST /api/Authentication/Authenticate; sent as Authorization: Bearer <token>. Valid for TokenExpireTime (one year in the delivered configuration).'
  name: bearer
  scheme: bearer
  type: http
- description: An access token from the customer identity provider (Keycloak, Microsoft Entra ID, Okta, Auth0, AD FS...) is exchanged at POST /api/Authentication/Exchange for a hub token; scopes openid, profile, email.
  name: oidc-exchange
  type: openIdConnect
- description: MQTT clients connect to the gateway broker with the MasterToken as user name.
  docs: https://proxus.io/docs/develop/mqtt/
  in: mqtt-username
  name: mqtt-master-token
  type: apiKey
- description: Historical import uses the device token in X-IoT-Token.
  docs: https://proxus.io/docs/reference/ports/
  header: X-IoT-Token
  in: header
  name: device-token
  type: apiKey
slug: proxus-io-authentication
source_filename: proxus-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://proxus.io/docs/develop/rest-api/\ndocs: https://proxus.io/docs/administer/single-sign-on/\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Token returned as plain text by POST /api/Authentication/Authenticate; sent as Authorization: Bearer <token>. Valid for TokenExpireTime (one year in the delivered configuration).'\n- name: oidc-exchange\n  type: openIdConnect\n  description: An access token from the customer identity provider (Keycloak, Microsoft Entra ID, Okta, Auth0, AD FS...) is exchanged at POST /api/Authentication/Exchange for a hub token; scopes openid, profile, email.\n- name: mqtt-master-token\n  type: apiKey\n  in: mqtt-username\n  description: MQTT clients connect to the gateway broker with the MasterToken as user name.\n  docs: https://proxus.io/docs/develop/mqtt/\n- name: device-token\n  type: apiKey\n  in: header\n  header: X-IoT-Token\n  description: Historical import uses\
  \ the device token in X-IoT-Token.\n  docs: https://proxus.io/docs/reference/ports/\nsummary: 'Self-hosted hub: user/password (+ optional TOTP) or OIDC token exchange yields a bearer JWT; MCP sign-in happens inside the conversation via auth_login.'\n"
source_yaml_url: https://artifacts.apis.io/proxus-io/authentication/proxus-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Industrial IoT
- Unified Namespace
- MCP
- OPC UA
- Modbus
- MQTT
- Manufacturing
- OData
- Historian
---
