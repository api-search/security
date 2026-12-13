---
anonymous_access: false
api_key_in:
- header
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Ultiplace Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Ultiplace secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Ultiplace
provider_slug: ultiplace-com
scheme_count: 3
schemes:
- description: OAuth 2.0 Authorization Code Flow (PKCE supporte). Backend supporte aussi en interne X-Ultiplace-Key et Bearer Firebase ID Token pour les integrations directes (voir https://www.ultiplace.com/ai/api-reference).
  flows:
  - authorizationUrl: https://www.ultiplace.com/api/mcp/oauth/authorize
    flow: authorizationCode
    scopes: 0
    tokenUrl: https://www.ultiplace.com/api/mcp/oauth/token
  name: oauth2
  sources:
  - openapi/ultiplace-com-openapi.json
  type: oauth2
- description: Cle API Ultiplace (format utp_live_xxx) pour les integrations serveur-a-serveur. A creer depuis votre espace organisateur.
  in: header
  name: apiKey
  parameter: X-Ultiplace-Key
  sources:
  - openapi/ultiplace-com-openapi.json
  type: apiKey
- bearerFormat: JWT
  description: 'Firebase ID Token (Authorization: Bearer xxx), reserve aux integrations cote application Ultiplace.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/ultiplace-com-openapi.json
  type: http
slug: ultiplace-com-authentication
source_filename: ultiplace-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/ultiplace-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.ultiplace.com/api/mcp/oauth/authorize\n    tokenUrl: https://www.ultiplace.com/api/mcp/oauth/token\n    scopes: 0\n  description: OAuth 2.0 Authorization Code Flow (PKCE supporte). Backend supporte aussi en\n    interne X-Ultiplace-Key et Bearer Firebase ID Token pour les integrations directes (voir\n    https://www.ultiplace.com/ai/api-reference).\n  sources:\n  - openapi/ultiplace-com-openapi.json\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Ultiplace-Key\n  description: Cle API Ultiplace (format utp_live_xxx) pour les integrations serveur-a-serveur.\n    A creer depuis votre espace organisateur.\n  sources:\n  - openapi/ultiplace-com-openapi.json\n\
  - name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Firebase ID Token (Authorization: Bearer xxx), reserve aux integrations cote\n    application Ultiplace.'\n  sources:\n  - openapi/ultiplace-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/ultiplace-com/authentication/ultiplace-com-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Trade Shows
- Artificial Intelligence
- Virtual Events
- Directory
- France
---
