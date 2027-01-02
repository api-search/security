---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Ordo Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ordo Labs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ordo Labs
provider_slug: ordo-labs
scheme_count: 1
schemes:
- bearer_methods:
  - header
  client_id_metadata_document_supported: true
  evidence:
  - status: 200
    url: https://app.ordolabs.ai/.well-known/oauth-authorization-server
  - status: 200
    url: https://app.ordolabs.ai/.well-known/oauth-protected-resource
  flows:
    authorizationCode:
      authorizationUrl: https://app.ordolabs.ai/oauth/authorize
      refreshUrl: https://app.ordolabs.ai/oauth/token
      tokenUrl: https://app.ordolabs.ai/oauth/token
  name: oauth2
  pkce: S256
  registration_endpoint: https://app.ordolabs.ai/oauth/register
  revocation_endpoint: https://app.ordolabs.ai/oauth/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  type: oauth2
slug: ordo-labs-authentication
source_filename: ordo-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://app.ordolabs.ai/.well-known/oauth-authorization-server\nsummary: >-\n  The Ordo application host (app.ordolabs.ai) publishes RFC 8414 OAuth authorization-server metadata and an\n  RFC 9728 protected-resource document naming itself as resource and authorization server. Authorization code\n  with PKCE (S256) and refresh tokens; dynamic client registration and client ID metadata documents are\n  advertised. No public developer documentation describes the API these tokens protect.\nschemes:\n  - name: oauth2\n    type: oauth2\n    flows:\n      authorizationCode:\n        authorizationUrl: https://app.ordolabs.ai/oauth/authorize\n        tokenUrl: https://app.ordolabs.ai/oauth/token\n        refreshUrl: https://app.ordolabs.ai/oauth/token\n    pkce: S256\n    bearer_methods: [header]\n    revocation_endpoint: https://app.ordolabs.ai/oauth/revoke\n    registration_endpoint: https://app.ordolabs.ai/oauth/register\n    token_endpoint_auth_methods:\
  \ [none, client_secret_basic, client_secret_post]\n    client_id_metadata_document_supported: true\n    evidence:\n      - url: https://app.ordolabs.ai/.well-known/oauth-authorization-server\n        status: 200\n      - url: https://app.ordolabs.ai/.well-known/oauth-protected-resource\n        status: 200\n"
source_yaml_url: https://artifacts.apis.io/ordo-labs/authentication/ordo-labs-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Laboratory
- Life Sciences
- Quality Control
- Compliance
- GxP
- Reporting
---
