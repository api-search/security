---
anonymous_access: false
api_key_in: []
api_specs:
- filename: smsvertpro-com-authentification-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Authentification API
  slug: smsvertpro-com-authentification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-authentification-api-openapi.yml
- filename: smsvertpro-com-compte-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Compte API
  slug: smsvertpro-com-compte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-compte-api-openapi.yml
- filename: smsvertpro-com-contacts-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Contacts API
  slug: smsvertpro-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-contacts-api-openapi.yml
- filename: smsvertpro-com-envoi-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Envoi API
  slug: smsvertpro-com-envoi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-envoi-api-openapi.yml
- filename: smsvertpro-com-liste-noire-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Liste noire API
  slug: smsvertpro-com-liste-noire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-liste-noire-api-openapi.yml
- filename: smsvertpro-com-otp-api-openapi.yml
  format: yaml
  label: SMS Vert Pro OTP API
  slug: smsvertpro-com-otp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-otp-api-openapi.yml
- filename: smsvertpro-com-rapports-et-reponses-api-openapi.yml
  format: yaml
  label: SMS Vert Pro Rapports et réponses API
  slug: smsvertpro-com-rapports-et-reponses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-rapports-et-reponses-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SMS Vert Pro Authentication
name_suffix: Authentication
oauth_flows: []
overview: SMS Vert Pro secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SMS Vert Pro
provider_slug: smsvertpro-com
scheme_count: 2
schemes:
- description: Token d'API obtenu avec `generate_token` (64 caractères).
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/smsvertpro-com-openapi.yml
  type: http
- dynamic_client_registration: https://www.smsvertpro.com/mcp/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://www.smsvertpro.com/mcp/oauth/authorize
      refreshUrl: https://www.smsvertpro.com/mcp/oauth/token
      scopes:
        mcp: MCP access
      tokenUrl: https://www.smsvertpro.com/mcp/oauth/token
  name: mcpOAuth
  pkce: S256
  sources:
  - https://www.smsvertpro.com/.well-known/oauth-authorization-server
  - https://www.smsvertpro.com/.well-known/oauth-authorization-server/mcp
  - https://www.smsvertpro.com/.well-known/oauth-protected-resource
  - https://www.smsvertpro.com/.well-known/oauth-protected-resource/mcp
  surface: MCP server https://www.smsvertpro.com/mcp
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  - none
  type: oauth2
slug: smsvertpro-com-authentication
source_filename: smsvertpro-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://www.smsvertpro.com/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Token d'API obtenu avec `generate_token` (64 caractères).\n  sources:\n  - openapi/smsvertpro-com-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  surface: MCP server https://www.smsvertpro.com/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.smsvertpro.com/mcp/oauth/authorize\n      tokenUrl: https://www.smsvertpro.com/mcp/oauth/token\n      refreshUrl: https://www.smsvertpro.com/mcp/oauth/token\n      scopes:\n        mcp: MCP access\n  pkce: S256\n  dynamic_client_registration: https://www.smsvertpro.com/mcp/oauth/register\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - client_secret_basic\n  - none\n  sources:\n  - https://www.smsvertpro.com/.well-known/oauth-authorization-server\n  - https://www.smsvertpro.com/.well-known/oauth-authorization-server/mcp\n\
  \  - https://www.smsvertpro.com/.well-known/oauth-protected-resource\n  - https://www.smsvertpro.com/.well-known/oauth-protected-resource/mcp\ndocs: https://www.smsvertpro.com/serveur-mcp-sms-heberge.php\n"
source_yaml_url: https://artifacts.apis.io/smsvertpro-com/authentication/smsvertpro-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- SMS
- Marketing
- Messaging
- France
- MCP
- OTP
- RCS
- Transactional Messaging
---
