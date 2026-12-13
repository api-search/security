---
anonymous_access: false
api_key_in: []
api_specs:
- filename: email-validation-org-a2a-api-openapi.yml
  format: yaml
  label: Email-Validation.org A2A API
  slug: email-validation-org-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-a2a-api-openapi.yml
- filename: email-validation-org-account-api-openapi.yml
  format: yaml
  label: Email-Validation.org Account API
  slug: email-validation-org-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-account-api-openapi.yml
- filename: email-validation-org-bulk-jobs-api-openapi.yml
  format: yaml
  label: Email-Validation.org Bulk jobs API
  slug: email-validation-org-bulk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-bulk-jobs-api-openapi.yml
- filename: email-validation-org-mcp-api-openapi.yml
  format: yaml
  label: Email-Validation.org MCP API
  slug: email-validation-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-mcp-api-openapi.yml
- filename: email-validation-org-service-api-openapi.yml
  format: yaml
  label: Email-Validation.org Service API
  slug: email-validation-org-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-service-api-openapi.yml
- filename: email-validation-org-validation-api-openapi.yml
  format: yaml
  label: Email-Validation.org Validation API
  slug: email-validation-org-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-validation-api-openapi.yml
auth_types: []
description: Authentication methods as documented on email-validation.org
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Email-Validation.org Authentication
name_suffix: Authentication
oauth_flows: []
overview: Email-Validation.org declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Email-Validation.org
provider_slug: email-validation-org
scheme_count: 2
schemes:
- evidence: If your tool cannot set Authorization , send the same key in X-Api-Key instead.
  header: X-Api-Key
  location: header
  name: X-Api-Key
  type: apiKey
- evidence: 'Clients register with dynamic client registration (RFC 7591) as public clients, use the authorization code flow with PKCE ( S256 only) and send the token as Authorization: Bearer <token> .'
  flows:
  - authorization_code
  how_to_obtain: Register a client via dynamic client registration, then follow the authorization code flow with PKCE to receive an access token.
  name: OAuth 2.1
  scopes:
  - validate
  - account:read
  - bulk
  type: oauth2
slug: email-validation-org-authentication
source_filename: email-validation-org-authentication.yml
source_heading: Authentication Profile
source_url: https://email-validation.org/docs/authentication/
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://email-validation.org/docs/authentication/\nsources:\n- https://email-validation.org/docs/authentication/\n- https://email-validation.org/tools/\n- https://email-validation.org/bounce-codes/500-5-5-6/\n- https://email-validation.org/bounce-codes/530-5-7-0/\ndescription: Authentication methods as documented on email-validation.org\nschemes:\n- type: apiKey\n  name: X-Api-Key\n  evidence: If your tool cannot set Authorization , send the same key in X-Api-Key instead.\n  location: header\n  header: X-Api-Key\n- type: oauth2\n  name: OAuth 2.1\n  evidence: 'Clients register with dynamic client registration (RFC 7591) as public clients, use the authorization code flow with PKCE ( S256\n    only) and send the token as Authorization: Bearer <token> .'\n  flows:\n  - authorization_code\n  scopes:\n  - validate\n  - account:read\n  - bulk\n  how_to_obtain: Register a client via dynamic\
  \ client registration, then follow the authorization code flow with PKCE to receive an access token.\ndocs: https://email-validation.org/docs/authentication/\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/email-validation-org/authentication/email-validation-org-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Email
- Validation
- Verification
---
