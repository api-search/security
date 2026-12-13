---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: mailshake-com-activity-api-openapi.yml
  format: yaml
  label: Mailshake Activity API
  slug: mailshake-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-activity-api-openapi.yml
- filename: mailshake-com-auth-api-openapi.yml
  format: yaml
  label: Mailshake Auth API
  slug: mailshake-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-auth-api-openapi.yml
- filename: mailshake-com-campaigns-api-openapi.yml
  format: yaml
  label: Mailshake Campaigns API
  slug: mailshake-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-campaigns-api-openapi.yml
- filename: mailshake-com-leads-api-openapi.yml
  format: yaml
  label: Mailshake Leads API
  slug: mailshake-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-leads-api-openapi.yml
- filename: mailshake-com-push-api-openapi.yml
  format: yaml
  label: Mailshake Push API
  slug: mailshake-com-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-push-api-openapi.yml
- filename: mailshake-com-recipients-api-openapi.yml
  format: yaml
  label: Mailshake Recipients API
  slug: mailshake-com-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-recipients-api-openapi.yml
- filename: mailshake-com-replies-api-openapi.yml
  format: yaml
  label: Mailshake Replies API
  slug: mailshake-com-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-replies-api-openapi.yml
- filename: mailshake-com-senders-api-openapi.yml
  format: yaml
  label: Mailshake Senders API
  slug: mailshake-com-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-senders-api-openapi.yml
- filename: mailshake-com-tasks-api-openapi.yml
  format: yaml
  label: Mailshake Tasks API
  slug: mailshake-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-tasks-api-openapi.yml
- filename: mailshake-com-team-api-openapi.yml
  format: yaml
  label: Mailshake Team API
  slug: mailshake-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-team-api-openapi.yml
- filename: mailshake-com-unsubscribes-api-openapi.yml
  format: yaml
  label: Mailshake Unsubscribes API
  slug: mailshake-com-unsubscribes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-unsubscribes-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: derived
name: Mailshake Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Mailshake secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Mailshake
provider_slug: mailshake-com
scheme_count: 4
schemes:
- description: 'Recommended. `Authorization: Bearer <api key>`. The same header also takes an OAuth access token: a value that is not an API key is checked as an OAuth token.'
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/mailshake-com-openapi.json
  type: http
- description: Deprecated (still works). The team's API key as the `apiKey` query or body parameter. Use bearerKey.
  in: query
  name: apiKeyQuery
  parameter: apiKey
  sources:
  - openapi/mailshake-com-openapi.json
  type: apiKey
- description: Deprecated (still works). The API key as the basic-auth username, with an empty password (`-u key:`). Use bearerKey.
  name: basicKey
  scheme: basic
  sources:
  - openapi/mailshake-com-openapi.json
  type: http
- flows:
  - authorizationUrl: https://app.mailshake.com/oauth/
    flow: authorizationCode
    scopes: 16
    tokenUrl: https://api.mailshake.com/2017-04-01/token
  name: oauth2
  sources:
  - openapi/mailshake-com-openapi.json
  type: oauth2
slug: mailshake-com-authentication
source_filename: mailshake-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/mailshake-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - query\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: 'Recommended. `Authorization: Bearer <api key>`. The same header also takes an\n    OAuth access token: a value that is not an API key is checked as an OAuth token.'\n  sources:\n  - openapi/mailshake-com-openapi.json\n- name: apiKeyQuery\n  type: apiKey\n  in: query\n  parameter: apiKey\n  description: Deprecated (still works). The team's API key as the `apiKey` query or body parameter.\n    Use bearerKey.\n  sources:\n  - openapi/mailshake-com-openapi.json\n- name: basicKey\n  type: http\n  scheme: basic\n  description: Deprecated (still works). The API key as the basic-auth username, with an empty\n    password (`-u key:`). Use bearerKey.\n  sources:\n  - openapi/mailshake-com-openapi.json\n- name:\
  \ oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.mailshake.com/oauth/\n    tokenUrl: https://api.mailshake.com/2017-04-01/token\n    scopes: 16\n  sources:\n  - openapi/mailshake-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/mailshake-com/authentication/mailshake-com-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- Sales
- Outreach
- Automation
- Email
---
