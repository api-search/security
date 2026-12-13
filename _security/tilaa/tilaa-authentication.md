---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tilaa-openapi-generated.yml
  format: yaml
  label: Tilaa REST API
  slug: tilaa-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilaa/openapi/_ae-authored/tilaa-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tilaa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tilaa declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tilaa
provider_slug: tilaa
scheme_count: 2
schemes:
- api: Tilaa REST API
  description: All endpoints require Basic Authentication. The main Tilaa user account cannot be used; an API user must be added to the customer account and its credentials used.
  docs: https://support.tilaa.com/hc/en-us/articles/36103674883602-Tilaa-API-Reference
  name: basicAuth
  scheme: basic
  type: http
- api: Tilaa GraphQL Platform API
  description: OAuth 2.0 bearer tokens obtained by exchanging username (email) and password at the Keycloak realm token endpoint; valid 1800 seconds, refreshable with the refresh_token.
  docs: https://support.tilaa.com/hc/en-us/articles/15789265923986-Getting-Started-with-the-Tilaa-GraphQL-API
  flow: password
  header: 'Authorization: Bearer <access_token>'
  name: oauth2
  refresh: grant_type=refresh_token
  token_lifetime_seconds: 1800
  token_url: https://auth.tilaa.com/realms/tilaa/protocol/openid-connect/token
  type: oauth2
slug: tilaa-authentication
source_filename: tilaa-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Tilaa authentication\ngenerated: '2026-11-24'\nmethod: searched\nsource: https://support.tilaa.com/hc/en-us/articles/36103674883602-Tilaa-API-Reference\ndocs: https://support.tilaa.com/hc/en-us/articles/36103674883602-Tilaa-API-Reference\nschemes:\n- name: basicAuth\n  api: Tilaa REST API\n  type: http\n  scheme: basic\n  description: All endpoints require Basic Authentication. The main Tilaa user account\n    cannot be used; an API user must be added to the customer account and its credentials\n    used.\n  docs: https://support.tilaa.com/hc/en-us/articles/36103674883602-Tilaa-API-Reference\n- name: oauth2\n  api: Tilaa GraphQL Platform API\n  type: oauth2\n  flow: password\n  token_url: https://auth.tilaa.com/realms/tilaa/protocol/openid-connect/token\n  token_lifetime_seconds: 1800\n  refresh: grant_type=refresh_token\n  header: 'Authorization: Bearer <access_token>'\n  description: OAuth 2.0 bearer tokens obtained by exchanging username (email) and\n    password at\
  \ the Keycloak realm token endpoint; valid 1800 seconds, refreshable\n    with the refresh_token.\n  docs: https://support.tilaa.com/hc/en-us/articles/15789265923986-Getting-Started-with-the-Tilaa-GraphQL-API\n"
source_yaml_url: https://artifacts.apis.io/tilaa/authentication/tilaa-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cloud Hosting
- VPS
- Infrastructure
- Serverless Containers
- Database
- GraphQL
- Netherlands
---
