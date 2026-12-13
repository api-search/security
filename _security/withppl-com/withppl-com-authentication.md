---
anonymous_access: false
api_key_in: []
api_specs:
- filename: withppl-com-account-api-openapi.yml
  format: yaml
  label: ppl Account API
  slug: withppl-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-account-api-openapi.yml
- filename: withppl-com-agent-api-openapi.yml
  format: yaml
  label: ppl Agent API
  slug: withppl-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-agent-api-openapi.yml
- filename: withppl-com-connect-api-openapi.yml
  format: yaml
  label: ppl Connect API
  slug: withppl-com-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-connect-api-openapi.yml
- filename: withppl-com-contacts-api-openapi.yml
  format: yaml
  label: ppl Contacts API
  slug: withppl-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-contacts-api-openapi.yml
- filename: withppl-com-interactions-api-openapi.yml
  format: yaml
  label: ppl Interactions API
  slug: withppl-com-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-interactions-api-openapi.yml
- filename: withppl-com-journal-api-openapi.yml
  format: yaml
  label: ppl Journal API
  slug: withppl-com-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-journal-api-openapi.yml
- filename: withppl-com-notes-api-openapi.yml
  format: yaml
  label: ppl Notes API
  slug: withppl-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-notes-api-openapi.yml
- filename: withppl-com-reminders-api-openapi.yml
  format: yaml
  label: ppl Reminders API
  slug: withppl-com-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-reminders-api-openapi.yml
- filename: withppl-com-search-api-openapi.yml
  format: yaml
  label: ppl Search API
  slug: withppl-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-search-api-openapi.yml
- filename: withppl-com-tasks-api-openapi.yml
  format: yaml
  label: ppl Tasks API
  slug: withppl-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-tasks-api-openapi.yml
- filename: withppl-com-webhooks-api-openapi.yml
  format: yaml
  label: ppl Webhooks API
  slug: withppl-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: ppl Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: ppl secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: ppl
provider_slug: withppl-com
scheme_count: 2
schemes:
- description: Connect-flow token, personal API key, or OAuth access token
  name: bearer
  scheme: bearer
  sources:
  - openapi/openapi.json
  - openapi/withppl-com-openapi.json
  type: http
- flows:
  - authorizationUrl: https://withppl.com/oauth/authorize
    flow: authorizationCode
    scopes: 13
    tokenUrl: https://withppl.com/oauth/token
  name: oauth2
  sources:
  - openapi/openapi.json
  - openapi/withppl-com-openapi.json
  type: oauth2
slug: withppl-com-authentication
source_filename: withppl-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/openapi.json, openapi/withppl-com-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Connect-flow token, personal API key, or OAuth access token\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://withppl.com/oauth/authorize\n    tokenUrl: https://withppl.com/oauth/token\n    scopes: 13\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/withppl-com/authentication/withppl-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Personal CRM
- AI Integration
- Contacts Management
- Privacy Focus
- Beta
---
