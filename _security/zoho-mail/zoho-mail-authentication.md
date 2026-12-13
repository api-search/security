---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zoho-mail-accounts-api-openapi.yml
  format: yaml
  label: Zoho Mail Accounts API
  slug: zoho-mail-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-mail/openapi/zoho-mail-accounts-api-openapi.yml
- filename: zoho-mail-folders-api-openapi.yml
  format: yaml
  label: Zoho Mail Folders API
  slug: zoho-mail-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-mail/openapi/zoho-mail-folders-api-openapi.yml
- filename: zoho-mail-messages-api-openapi.yml
  format: yaml
  label: Zoho Mail Messages API
  slug: zoho-mail-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-mail/openapi/zoho-mail-messages-api-openapi.yml
- filename: zoho-mail-organization-api-openapi.yml
  format: yaml
  label: Zoho Mail Organization API
  slug: zoho-mail-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-mail/openapi/zoho-mail-organization-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Zoho Mail Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Zoho Mail secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Zoho Mail
provider_slug: zoho-mail
scheme_count: 1
schemes:
- flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
    flow: authorizationCode
    scopes: 11
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: OAuth2
  sources:
  - openapi/zoho-mail-accounts-api-openapi.yml
  - openapi/zoho-mail-folders-api-openapi.yml
  - openapi/zoho-mail-messages-api-openapi.yml
  - openapi/zoho-mail-organization-api-openapi.yml
  type: oauth2
slug: zoho-mail-authentication
source_filename: zoho-mail-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/zoho-mail-accounts-api-openapi.yml, openapi/zoho-mail-folders-api-openapi.yml,\n  openapi/zoho-mail-messages-api-openapi.yml, openapi/zoho-mail-organization-api-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n    scopes: 11\n  sources:\n  - openapi/zoho-mail-accounts-api-openapi.yml\n  - openapi/zoho-mail-folders-api-openapi.yml\n  - openapi/zoho-mail-messages-api-openapi.yml\n  - openapi/zoho-mail-organization-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/zoho-mail/authentication/zoho-mail-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Email
- Mail
- Collaboration
- Messaging
- Calendar
- Contacts
- Organization Management
- Software-as-a-Service
---
