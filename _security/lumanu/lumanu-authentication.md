---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lumanu-funding-api-openapi.yml
  format: yaml
  label: Lumanu Funding API
  slug: lumanu-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-funding-api-openapi.yml
- filename: lumanu-payable-api-openapi.yml
  format: yaml
  label: Lumanu Payable API
  slug: lumanu-payable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-payable-api-openapi.yml
- filename: lumanu-role-api-openapi.yml
  format: yaml
  label: Lumanu Role API
  slug: lumanu-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-role-api-openapi.yml
- filename: lumanu-user-api-openapi.yml
  format: yaml
  label: Lumanu User API
  slug: lumanu-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-user-api-openapi.yml
- filename: lumanu-workspace-api-openapi.yml
  format: yaml
  label: Lumanu Workspace API
  slug: lumanu-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-workspace-api-openapi.yml
auth_types: []
description: Lumanu Partner API supports OAuth 2.0 client credentials flow and OAuth 2.0 authorization code flow.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Lumanu Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lumanu declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Lumanu
provider_slug: lumanu
scheme_count: 2
schemes:
- evidence: The Client Credentials flow provides secure server-to-server authentication for applications that manage their own workspaces.
  flows:
  - client_credentials
  how_to_obtain: You will receive a Client ID and Client Secret from Lumanu. To request them, see Request API Access.
  name: Client Credentials Flow
  token_url: https://{environment-auth-domain}/oauth/token
  type: oauth2
- authorize_url: https://{api-host}/api/oauth/authorize
  evidence: The OAuth Authorization Code flow enables third-party applications to act on behalf of users with their explicit consent.
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: Contact Lumanu to register your application and receive a Client ID, Client Secret, and Allowed Redirect URIs.
  name: OAuth Authorization Code Flow
  scopes:
  - openid
  - profile
  - email
  token_url: https://{environment-auth-domain}/oauth/token
  type: oauth2
slug: lumanu-authentication
source_filename: lumanu-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.lumanu.com/docs/authentication.md
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.lumanu.com/docs/authentication.md\nsources:\n- https://developers.lumanu.com/docs/authentication.md\n- https://developers.lumanu.com/docs/authentication\n- https://help.lumanu.com/articles/how-to-enable-2-factor-authentication\n- https://help.lumanu.com/articles/how-to-reset-2-factor-authentication\ndescription: Lumanu Partner API supports OAuth 2.0 client credentials flow and OAuth 2.0 authorization code flow.\nschemes:\n- type: oauth2\n  name: Client Credentials Flow\n  evidence: The Client Credentials flow provides secure server-to-server authentication for applications that manage their own workspaces.\n  flows:\n  - client_credentials\n  token_url: https://{environment-auth-domain}/oauth/token\n  how_to_obtain: You will receive a Client ID and Client Secret from Lumanu. To request them, see Request API Access.\n- type: oauth2\n  name: OAuth Authorization\
  \ Code Flow\n  evidence: The OAuth Authorization Code flow enables third-party applications to act on behalf of users with their explicit consent.\n  flows:\n  - authorization_code\n  - refresh_token\n  token_url: https://{environment-auth-domain}/oauth/token\n  authorize_url: https://{api-host}/api/oauth/authorize\n  scopes:\n  - openid\n  - profile\n  - email\n  how_to_obtain: Contact Lumanu to register your application and receive a Client ID, Client Secret, and Allowed Redirect URIs.\ndocs: https://developers.lumanu.com/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/lumanu/authentication/lumanu-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Payments
- Compliance
- Creator Economy
- Fintech
---
