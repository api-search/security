---
anonymous_access: false
api_key_in: []
api_specs:
- filename: loginid-auth-api-openapi.yml
  format: yaml
  label: LoginID Auth API
  slug: loginid-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-auth-api-openapi.yml
- filename: loginid-client-events-api-openapi.yml
  format: yaml
  label: LoginID Client Events API
  slug: loginid-client-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-client-events-api-openapi.yml
- filename: loginid-mfa-api-openapi.yml
  format: yaml
  label: LoginID Mfa API
  slug: loginid-mfa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-mfa-api-openapi.yml
- filename: loginid-passkeys-api-openapi.yml
  format: yaml
  label: LoginID Passkeys API
  slug: loginid-passkeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-passkeys-api-openapi.yml
- filename: loginid-reg-api-openapi.yml
  format: yaml
  label: LoginID Reg API
  slug: loginid-reg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-reg-api-openapi.yml
- filename: loginid-tx-api-openapi.yml
  format: yaml
  label: LoginID Tx API
  slug: loginid-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-tx-api-openapi.yml
auth_types: []
description: Authentication schemes as published on LoginID pages
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: LoginID Authentication
name_suffix: Authentication
oauth_flows: []
overview: LoginID declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: LoginID
provider_slug: loginid
scheme_count: 1
schemes:
- evidence: AIGW authenticates the configured merchant-AS client using a JWT client assertion signed by the same Resource signing key.
  flows:
  - client_credentials
  name: private_key_jwt
  type: oauth2
slug: loginid-authentication
source_filename: loginid-authentication.yml
source_heading: Authentication Profile
source_url: https://build.loginid.ai/merchant-integration/authorization-server/
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://build.loginid.ai/merchant-integration/authorization-server/\nsources:\n- https://build.loginid.ai/merchant-integration/authorization-server/\n- https://loginid.ai/passkey-authentication-provider\n- https://loginid.ai/agent-authentication\n- https://docs.aigw.loginid.ai/agent-integration/discover-authentication\ndescription: Authentication schemes as published on LoginID pages\nschemes:\n- type: oauth2\n  name: private_key_jwt\n  evidence: AIGW authenticates the configured merchant-AS client using a JWT client assertion signed by the same Resource signing key.\n  flows:\n  - client_credentials\ndocs: https://build.loginid.ai/merchant-integration/authorization-server/\n"
source_yaml_url: https://artifacts.apis.io/loginid/authentication/loginid-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Authentication
- Artificial Intelligence
- Identity
- OAuth
- Security
---
