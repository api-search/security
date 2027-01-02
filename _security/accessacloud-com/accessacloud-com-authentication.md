---
anonymous_access: false
api_key_in: []
auth_types:
- openIdConnect
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Access Workspace Authentication
name_suffix: Authentication
oauth_flows: []
overview: Access Workspace secures its APIs with openIdConnect across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Access Workspace
provider_slug: accessacloud-com
scheme_count: 1
schemes:
- authorization_endpoint: https://identity.accessacloud.com/connect/authorize
  code_challenge_methods_supported:
  - plain
  - S256
  grant_types_supported:
  - authorization_code
  - client_credentials
  - refresh_token
  - implicit
  - password
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:openid:params:grant-type:ciba
  issuer: https://identity.accessacloud.com
  jwks_uri: https://identity.accessacloud.com/.well-known/openid-configuration/jwks
  name: Access Identity
  observed_pkce_in_use: S256
  openIdConnectUrl: https://identity.accessacloud.com/.well-known/openid-configuration
  scopes_supported:
  - email
  - roles
  - profile
  - openid
  - offline_access
  token_endpoint: https://identity.accessacloud.com/connect/token
  token_endpoint_auth_methods_supported:
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  type: openIdConnect
slug: accessacloud-com-authentication
source_filename: accessacloud-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: https://identity.accessacloud.com/.well-known/openid-configuration\nnote: >-\n  Access Identity (identity.accessacloud.com) is the OpenID Connect provider that Access Workspace\n  apps on accessacloud.com redirect to for sign-in (datahub.accessacloud.com sends the browser to\n  identity.accessacloud.com/connect/authorize with client_id access.cloud.datahub). Values below are\n  read verbatim from its anonymous discovery document (HTTP 200). No public API reference documents\n  how third parties obtain client credentials; no authentication endpoint was called.\nschemes:\n- type: openIdConnect\n  name: Access Identity\n  openIdConnectUrl: https://identity.accessacloud.com/.well-known/openid-configuration\n  issuer: https://identity.accessacloud.com\n  authorization_endpoint: https://identity.accessacloud.com/connect/authorize\n  token_endpoint: https://identity.accessacloud.com/connect/token\n  jwks_uri: https://identity.accessacloud.com/.well-known/openid-configuration/jwks\n\
  \  scopes_supported: [email, roles, profile, openid, offline_access]\n  grant_types_supported: [authorization_code, client_credentials, refresh_token, implicit, password, 'urn:ietf:params:oauth:grant-type:device_code', 'urn:openid:params:grant-type:ciba']\n  token_endpoint_auth_methods_supported: [client_secret_basic, client_secret_post, private_key_jwt]\n  code_challenge_methods_supported: [plain, S256]\n  observed_pkce_in_use: S256\nsummary:\n  primary: openIdConnect\n  pkce: supported (S256 observed in the datahub sign-in redirect)\n  dpop: advertised (dpop_signing_alg_values_supported present in discovery)\n  par: advertised (pushed_authorization_request_endpoint present)\n"
source_yaml_url: https://artifacts.apis.io/accessacloud-com/authentication/accessacloud-com-authentication.yml
summary_line: openIdConnect · 1 scheme
tags:
- Company
- Business Software
- Cloud Platform
- ERP
- Identity
- OpenID Connect
- SaaS
---
