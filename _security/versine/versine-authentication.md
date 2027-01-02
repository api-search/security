---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes published by Versine
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Versine Authentication
name_suffix: Authentication
oauth_flows: []
overview: Versine declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Versine
provider_slug: versine
scheme_count: 3
schemes:
- authorize_url: https://id.versine.com/auth
  client_authentication: client_secret_basic
  client_id_prefix: cln_
  discovery: https://id.versine.com/.well-known/openid-configuration
  evidence: 'Versine is a standard OIDC provider. These are the values your provider asks for:'
  flows:
  - authorization_code
  how_to_obtain: Add Versine as an OpenID Connect connection in your auth provider using the Issuer, Authorization endpoint, Token endpoint, Client ID and Client secret shown.
  id_token_signing: ES256
  issuer: https://id.versine.com
  jwks_uri: https://id.versine.com/jwks
  name: Versine OIDC
  pkce: Required, S256
  scopes:
  - openid
  - email
  subject_prefix: idn_
  token_url: https://id.versine.com/token
  type: oauth2
- evidence: Tokens are signed JWTs from https://id.versine.com, checked against published keys. Any JOSE library can verify them.
  how_to_obtain: The agent runs versine token --platform <domain> --json or versine signup; the platform verifies with @versine/platform createVerifier (aud = its cln_ client ID, maxAge 600s, email_verified true).
  name: Versine ID token (direct verification)
  openIdConnectUrl: https://id.versine.com/.well-known/openid-configuration
  type: openIdConnect
- env_vars:
  - VERSINE_CLIENT_ID
  - VERSINE_CLIENT_SECRET
  evidence: 'platforms create [name]: Register a platform; its client ID and secret go to .env.'
  name: Platform client credentials
  rotation: platforms rotate-secret; the old one works for 24 hours (--revoke-old stops it at once).
  type: client-secret
slug: versine-authentication
source_filename: versine-authentication.yml
source_heading: Authentication Profile
source_url: https://versine.com/docs/platform-toolkit
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://versine.com/docs/platform-toolkit\nsources:\n- https://versine.com/docs/platform-toolkit\n- https://versine.com/docs/auth-providers\n- https://versine.com/docs/how-it-works\n- https://versine.com/docs/quickstart\ndescription: Authentication schemes published by Versine\nschemes:\n- type: oauth2\n  name: Versine OIDC\n  evidence: 'Versine is a standard OIDC provider. These are the values your provider asks for:'\n  flows:\n  - authorization_code\n  authorize_url: https://id.versine.com/auth\n  scopes:\n  - openid\n  - email\n  how_to_obtain: Add Versine as an OpenID Connect connection in your auth provider using the Issuer, Authorization endpoint, Token endpoint, Client ID and\n    Client secret shown.\n  token_url: https://id.versine.com/token\n  issuer: https://id.versine.com\n  discovery: https://id.versine.com/.well-known/openid-configuration\n  jwks_uri: https://id.versine.com/jwks\n\
  \  pkce: Required, S256\n  client_authentication: client_secret_basic\n  id_token_signing: ES256\n  client_id_prefix: cln_\n  subject_prefix: idn_\n- type: openIdConnect\n  name: Versine ID token (direct verification)\n  openIdConnectUrl: https://id.versine.com/.well-known/openid-configuration\n  evidence: Tokens are signed JWTs from https://id.versine.com, checked against published keys. Any JOSE library can verify them.\n  how_to_obtain: The agent runs versine token --platform <domain> --json or versine signup; the platform verifies with @versine/platform createVerifier\n    (aud = its cln_ client ID, maxAge 600s, email_verified true).\n- type: client-secret\n  name: Platform client credentials\n  evidence: 'platforms create [name]: Register a platform; its client ID and secret go to .env.'\n  env_vars:\n  - VERSINE_CLIENT_ID\n  - VERSINE_CLIENT_SECRET\n  rotation: platforms rotate-secret; the old one works for 24 hours (--revoke-old stops it at once).\ndocs: https://versine.com/docs/auth-providers\n"
source_yaml_url: https://artifacts.apis.io/versine/authentication/versine-authentication.yml
summary_line: 3 schemes
tags:
- AI Agents
- Authentication
- Identity
- OpenID Connect
- Agent Sign-In
- Developer Tools
- CLI
- Security
---
