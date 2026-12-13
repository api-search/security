---
anonymous_access: false
api_key_in: []
api_specs:
- filename: latch-access-management-api-openapi.yml
  format: yaml
  label: Latch Access Management API
  slug: latch-access-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-access-management-api-openapi.yml
- filename: latch-buildings-api-openapi.yml
  format: yaml
  label: Latch Buildings API
  slug: latch-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-buildings-api-openapi.yml
- filename: latch-doors-and-keys-api-openapi.yml
  format: yaml
  label: Latch Doors and Keys API
  slug: latch-doors-and-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-doors-and-keys-api-openapi.yml
- filename: latch-partner-authentication-api-openapi.yml
  format: yaml
  label: Latch Partner Authentication API
  slug: latch-partner-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-partner-authentication-api-openapi.yml
- filename: latch-user-authentication-api-openapi.yml
  format: yaml
  label: Latch User Authentication API
  slug: latch-user-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-user-authentication-api-openapi.yml
- filename: latch-users-api-openapi.yml
  format: yaml
  label: Latch Users API
  slug: latch-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latch/openapi/latch-users-api-openapi.yml
auth_types: []
description: Latch uses Auth0 OAuth2 passwordless flow for authentication and token refresh.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Latch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Latch declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Latch
provider_slug: latch
scheme_count: 2
schemes:
- evidence: Passwordless Authorization endpoint
  flows:
  - passwordless
  how_to_obtain: Obtain client_id and client_secret from the Auth0 regular web application configuration.
  name: Auth0
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_url: https://auth.prod.latch.com/v1/oauth/token
  type: oauth2
- evidence: Auth0 token refresh endpoint
  flows:
  - refresh_token
  how_to_obtain: Use the refresh_token returned from the passwordless authentication request.
  name: Auth0
  token_url: https://auth.prod.latch.com/v1/oauth/token
  type: oauth2
slug: latch-authentication
source_filename: latch-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.door.com/reference/completeauthentication.md
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.door.com/reference/completeauthentication.md\nsources:\n- https://developers.door.com/reference/completeauthentication.md\n- https://developers.door.com/reference/refreshtoken.md\ndescription: Latch uses Auth0 OAuth2 passwordless flow for authentication and token refresh.\nschemes:\n- type: oauth2\n  name: Auth0\n  evidence: Passwordless Authorization endpoint\n  flows:\n  - passwordless\n  token_url: https://auth.prod.latch.com/v1/oauth/token\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  how_to_obtain: Obtain client_id and client_secret from the Auth0 regular web application configuration.\n- type: oauth2\n  name: Auth0\n  evidence: Auth0 token refresh endpoint\n  flows:\n  - refresh_token\n  token_url: https://auth.prod.latch.com/v1/oauth/token\n  how_to_obtain: Use the refresh_token returned from the passwordless authentication request.\n\
  docs: https://developers.door.com/reference/completeauthentication.md\n"
source_yaml_url: https://artifacts.apis.io/latch/authentication/latch-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Smart-Access
- IoT
- Property Management
- Security
---
