---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Raidiam APIs as described in the documentation.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Raidiam Authentication
name_suffix: Authentication
oauth_flows: []
overview: Raidiam declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Raidiam
provider_slug: raidiam
scheme_count: 3
schemes:
- evidence: tls_client_auth -- Mutual-TLS Client Authentication and Certificate-Bound Access Tokens RFC8705
  flows:
  - client_credentials
  how_to_obtain: Add Transport Certificate to Application Configuration and use the mTLS endpoint aliases.
  location: header
  name: tls_client_auth
  scopes:
  - directory:software
  token_url: https://matls-auth.sandbox.raidiam.io/token
  type: mtls
- evidence: private_key_jwt - Assertion Framework for OAuth 2.0 Client Authentication RFC7521
  flows:
  - client_credentials
  how_to_obtain: Add a signing certificate with public and private keys to the application and use the private_key_jwt method.
  location: body
  name: private_key_jwt
  scopes:
  - directory:software
  token_url: https://auth.sandbox.raidiam.io/token
  type: jwt
- evidence: Client Secret Basic Client Authentication In client_secret_basic client authentication method, confidential clients use a combination of their client identifier and secret to authenticate to Authorization Server.
  flows:
  - client_credentials
  header: Authorization
  how_to_obtain: Provide client_id and client_secret in the Authorization header using Basic authentication.
  location: header
  name: client_secret_basic
  scopes:
  - directory:software
  token_url: https://auth.sandbox.raidiam.io/token
  type: http-basic
slug: raidiam-authentication
source_filename: raidiam-authentication.yml
source_heading: Authentication Profile
source_url: https://www.raidiam.com/developers/docs/concepts/registration-frameworks
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.raidiam.com/developers/docs/concepts/registration-frameworks\nsources:\n- https://www.raidiam.com/developers/docs/concepts/registration-frameworks\n- https://www.raidiam.com/developers/docs/apis/security-and-authentication/security-and-authentication-overview\n- https://www.raidiam.com/developers/docs/apis/security-and-authentication/obtain-access-token-client-credentials-flow\n- https://www.raidiam.com/developers/docs/get-started/getting-started-with-setting-up-trust-framework-for-open-private-ecosystem\ndescription: Authentication methods for Raidiam APIs as described in the documentation.\nschemes:\n- type: mtls\n  name: tls_client_auth\n  evidence: tls_client_auth -- Mutual-TLS Client Authentication and Certificate-Bound Access Tokens RFC8705\n  location: header\n  flows:\n  - client_credentials\n  token_url: https://matls-auth.sandbox.raidiam.io/token\n  scopes:\n\
  \  - directory:software\n  how_to_obtain: Add Transport Certificate to Application Configuration and use the mTLS endpoint aliases.\n- type: jwt\n  name: private_key_jwt\n  evidence: private_key_jwt - Assertion Framework for OAuth 2.0 Client Authentication RFC7521\n  location: body\n  flows:\n  - client_credentials\n  token_url: https://auth.sandbox.raidiam.io/token\n  scopes:\n  - directory:software\n  how_to_obtain: Add a signing certificate with public and private keys to the application and use the private_key_jwt method.\n- type: http-basic\n  name: client_secret_basic\n  evidence: Client Secret Basic Client Authentication In client_secret_basic client authentication method, confidential clients use a combination\n    of their client identifier and secret to authenticate to Authorization Server.\n  location: header\n  header: Authorization\n  flows:\n  - client_credentials\n  token_url: https://auth.sandbox.raidiam.io/token\n  scopes:\n  - directory:software\n  how_to_obtain: Provide\
  \ client_id and client_secret in the Authorization header using Basic authentication.\ndocs: https://www.raidiam.com/developers/docs/concepts/registration-frameworks\n"
source_yaml_url: https://artifacts.apis.io/raidiam/authentication/raidiam-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Trust
- Infrastructure
- Digital Ecosystem
- Artificial Intelligence
- Identity
---
