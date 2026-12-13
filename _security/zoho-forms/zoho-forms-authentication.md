---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zoho-forms-forms-api-openapi.yml
  format: yaml
  label: Zoho Forms Forms API
  slug: zoho-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-forms-api-openapi.yml
- filename: zoho-forms-records-api-openapi.yml
  format: yaml
  label: Zoho Forms Records API
  slug: zoho-forms-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-records-api-openapi.yml
- filename: zoho-forms-reports-api-openapi.yml
  format: yaml
  label: Zoho Forms Reports API
  slug: zoho-forms-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-reports-api-openapi.yml
- filename: zoho-forms-files-api-openapi.yml
  format: yaml
  label: Zoho Forms Files API
  slug: zoho-forms-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-files-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zoho Forms Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Zoho Forms secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Zoho Forms
provider_slug: zoho-forms
scheme_count: 1
schemes:
- flows:
  - authorizationUrl: https://accounts.zoho.com/oauth/v2/auth
    flow: authorizationCode
    scopes: 10
    tokenUrl: https://accounts.zoho.com/oauth/v2/token
  name: Zoho_Auth
  sources:
  - openapi/zoho-forms-files-api-openapi.yml
  - openapi/zoho-forms-forms-api-openapi.yml
  - openapi/zoho-forms-records-api-openapi.yml
  - openapi/zoho-forms-reports-api-openapi.yml
  type: oauth2
slug: zoho-forms-authentication
source_filename: zoho-forms-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://www.zoho.com/forms/help/restapi/v1/oauth/\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: Zoho_Auth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.zoho.com/oauth/v2/auth\n    tokenUrl: https://accounts.zoho.com/oauth/v2/token\n    scopes: 10\n  sources:\n  - openapi/zoho-forms-files-api-openapi.yml\n  - openapi/zoho-forms-forms-api-openapi.yml\n  - openapi/zoho-forms-records-api-openapi.yml\n  - openapi/zoho-forms-reports-api-openapi.yml\ndocs: https://www.zoho.com/forms/help/restapi/v1/oauth/\nnotes:\n- 'Authorization header value must start with Zoho-oauthtoken followed by a space\n  and the token (Authorization: Zoho-oauthtoken <access_token>).'\n- Authorization URL https://accounts.zoho.{dc}/oauth/v2/auth; token and refresh URL\n  https://accounts.zoho.{dc}/oauth/v2/token; revoke https://accounts.zoho.{dc}/oauth/v2/token/revoke.\n\
  - An access token is valid for one hour and works only in the data center that issued\n  it; ten data centers (com, eu, in, com.au, jp, ca, sa, ae, uk, com.cn) each have\n  their own API domain and accounts server.\n- 'Client types: server-based, client-based, mobile-based, non-browser based, self\n  client; register in the Zoho API Console.'\n"
source_yaml_url: https://artifacts.apis.io/zoho-forms/authentication/zoho-forms-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Forms
- Form Builder
- Surveys
- Data Collection
- Workflow Automation
- No-Code
- Zoho
---
