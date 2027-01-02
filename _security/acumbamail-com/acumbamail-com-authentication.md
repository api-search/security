---
anonymous_access: false
api_key_in: []
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Acumbamail Authentication
name_suffix: Authentication
oauth_flows: []
overview: Acumbamail secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Acumbamail
provider_slug: acumbamail-com
scheme_count: 2
schemes:
- applies_to: Acumbamail API (https://acumbamail.com/api/1/)
  description: Para poder autentificarse contra nuestra API se necesita el auth token. The token is shown in the API docs page only to a logged-in account and is sent as the auth_token parameter on every function call.
  in: query/form-data parameter
  name: auth_token
  parameter: auth_token
  source: https://acumbamail.com/apidoc/
  type: apiKey
- applies_to: Acumbamail MCP server (https://acumbamail.com/mcp)
  bearer_methods:
  - header
  docs: https://soporte.acumbamail.com/article/542-acumbamail-mcp
  dynamic_client_registration: https://acumbamail.com/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://acumbamail.com/oauth/authorize/
      refreshUrl: https://acumbamail.com/oauth/token/
      scopes:
        acumba:read: 'Lectura: consultar datos de tu cuenta'
        acumba:write: 'Lectura y escritura: además, crear y modificar (listas, suscriptores, plantillas, campañas…)'
      tokenUrl: https://acumbamail.com/oauth/token/
  name: oauth2
  pkce: S256
  revocation_endpoint: https://acumbamail.com/oauth/revoke_token/
  source: https://acumbamail.com/.well-known/oauth-authorization-server
  type: oauth2
slug: acumbamail-com-authentication
source_filename: acumbamail-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://acumbamail.com/apidoc/\ndocs: https://acumbamail.com/apidoc/\nschemes:\n- name: auth_token\n  type: apiKey\n  in: query/form-data parameter\n  parameter: auth_token\n  applies_to: Acumbamail API (https://acumbamail.com/api/1/)\n  description: Para poder autentificarse contra nuestra API se necesita el auth token. The token is shown in the API docs page only to a logged-in account and is sent as the auth_token parameter on every function call.\n  source: https://acumbamail.com/apidoc/\n- name: oauth2\n  type: oauth2\n  applies_to: Acumbamail MCP server (https://acumbamail.com/mcp)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://acumbamail.com/oauth/authorize/\n      tokenUrl: https://acumbamail.com/oauth/token/\n      refreshUrl: https://acumbamail.com/oauth/token/\n      scopes:\n        acumba:read: 'Lectura: consultar datos de tu cuenta'\n        acumba:write: 'Lectura y escritura: además, crear\
  \ y modificar (listas, suscriptores, plantillas, campañas…)'\n  pkce: S256\n  dynamic_client_registration: https://acumbamail.com/oauth/register\n  revocation_endpoint: https://acumbamail.com/oauth/revoke_token/\n  bearer_methods:\n  - header\n  source: https://acumbamail.com/.well-known/oauth-authorization-server\n  docs: https://soporte.acumbamail.com/article/542-acumbamail-mcp\n"
source_yaml_url: https://artifacts.apis.io/acumbamail-com/authentication/acumbamail-com-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- email marketing
- sms marketing
- whatsapp
- landing pages
- marketing automation
- Email
- Transactional Email
- MCP
---
