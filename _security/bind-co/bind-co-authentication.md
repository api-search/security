---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bind-co-contacts-api-openapi.yml
  format: yaml
  label: bind.co Contacts API
  slug: bind-co-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-contacts-api-openapi.yml
- filename: bind-co-drafts-api-openapi.yml
  format: yaml
  label: bind.co Drafts API
  slug: bind-co-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-drafts-api-openapi.yml
- filename: bind-co-emails-api-openapi.yml
  format: yaml
  label: bind.co Emails API
  slug: bind-co-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-emails-api-openapi.yml
- filename: bind-co-oauth2-api-openapi.yml
  format: yaml
  label: bind.co O Auth2 API
  slug: bind-co-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-oauth2-api-openapi.yml
- filename: bind-co-oauth2-client-webhook-management-developer-api-openapi.yml
  format: yaml
  label: bind.co OAuth2 Client Webhook Management (Developer) API
  slug: bind-co-oauth2-client-webhook-management-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-oauth2-client-webhook-management-developer-api-openapi.yml
- filename: bind-co-operations-catalogue-api-openapi.yml
  format: yaml
  label: bind.co Operations Catalogue API
  slug: bind-co-operations-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-catalogue-api-openapi.yml
- filename: bind-co-operations-cra-eligible-expenses-api-openapi.yml
  format: yaml
  label: bind.co Operations:cra Eligible Expenses API
  slug: bind-co-operations-cra-eligible-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-cra-eligible-expenses-api-openapi.yml
- filename: bind-co-operations-expenses-api-openapi.yml
  format: yaml
  label: bind.co Operations:expenses API
  slug: bind-co-operations-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-expenses-api-openapi.yml
- filename: bind-co-operations-payroll-operations-api-openapi.yml
  format: yaml
  label: bind.co Operations:payroll Operations API
  slug: bind-co-operations-payroll-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-payroll-operations-api-openapi.yml
- filename: bind-co-operations-to-dos-api-openapi.yml
  format: yaml
  label: bind.co Operations:to Dos API
  slug: bind-co-operations-to-dos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-to-dos-api-openapi.yml
- filename: bind-co-profile-api-openapi.yml
  format: yaml
  label: bind.co Profile API
  slug: bind-co-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-profile-api-openapi.yml
auth_types: []
description: Authentication uses OAuth 2.0 with the authorization code grant and PKCE.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: bind.co Authentication
name_suffix: Authentication
oauth_flows: []
overview: bind.co declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: bind.co
provider_slug: bind-co
scheme_count: 1
schemes:
- authorize_url: https://api.bind.co/oauth2/authorize
  evidence: 'Authorization uses OAuth 2.0 with PKCE, and PKCE is required: method `S256` only.'
  flows:
  - authorization_code
  how_to_obtain: Register an application to get a client_id and client_secret, then send the user to the authorize URL and exchange the returned code for tokens at the token endpoint using HTTP Basic.
  name: OAuth 2.0
  type: oauth2
slug: bind-co-authentication
source_filename: bind-co-authentication.yml
source_heading: Authentication Profile
source_url: https://bind.co/docs/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://bind.co/docs/authentication.md\nsources:\n- https://bind.co/docs/authentication.md\n- https://bind.co/docs/authentication\n- https://bind.co/docs/quickstart.md\n- https://bind.co/docs/quickstart\ndescription: Authentication uses OAuth 2.0 with the authorization code grant and PKCE.\nschemes:\n- type: oauth2\n  name: OAuth 2.0\n  evidence: 'Authorization uses OAuth 2.0 with PKCE, and PKCE is required: method `S256` only.'\n  flows:\n  - authorization_code\n  authorize_url: https://api.bind.co/oauth2/authorize\n  how_to_obtain: Register an application to get a client_id and client_secret, then send the user to the authorize URL and exchange the returned\n    code for tokens at the token endpoint using HTTP Basic.\ndocs: https://bind.co/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/bind-co/authentication/bind-co-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Email
- Inbox
- Gmail
- Outlook
- Contacts
- Consent
- OAuth
- Webhook
- AI Agents
---
