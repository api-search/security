---
anonymous_access: false
api_key_in: []
api_specs:
- filename: telerivet-com-airtimetransaction-api-openapi.yml
  format: yaml
  label: Telerivet Airtime Transaction API
  slug: telerivet-com-airtimetransaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-airtimetransaction-api-openapi.yml
- filename: telerivet-com-campaign-api-openapi.yml
  format: yaml
  label: Telerivet Campaign API
  slug: telerivet-com-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-campaign-api-openapi.yml
- filename: telerivet-com-contact-api-openapi.yml
  format: yaml
  label: Telerivet Contact API
  slug: telerivet-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-contact-api-openapi.yml
- filename: telerivet-com-dashboard-api-openapi.yml
  format: yaml
  label: Telerivet Dashboard API
  slug: telerivet-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-dashboard-api-openapi.yml
- filename: telerivet-com-datatable-api-openapi.yml
  format: yaml
  label: Telerivet Data Table API
  slug: telerivet-com-datatable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-datatable-api-openapi.yml
- filename: telerivet-com-group-api-openapi.yml
  format: yaml
  label: Telerivet Group API
  slug: telerivet-com-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-group-api-openapi.yml
- filename: telerivet-com-label-api-openapi.yml
  format: yaml
  label: Telerivet Label API
  slug: telerivet-com-label-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-label-api-openapi.yml
- filename: telerivet-com-message-api-openapi.yml
  format: yaml
  label: Telerivet Message API
  slug: telerivet-com-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-message-api-openapi.yml
- filename: telerivet-com-messagetemplate-api-openapi.yml
  format: yaml
  label: Telerivet Message Template API
  slug: telerivet-com-messagetemplate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-messagetemplate-api-openapi.yml
- filename: telerivet-com-organization-api-openapi.yml
  format: yaml
  label: Telerivet Organization API
  slug: telerivet-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-organization-api-openapi.yml
- filename: telerivet-com-phone-api-openapi.yml
  format: yaml
  label: Telerivet Phone API
  slug: telerivet-com-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-phone-api-openapi.yml
- filename: telerivet-com-project-api-openapi.yml
  format: yaml
  label: Telerivet Project API
  slug: telerivet-com-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-project-api-openapi.yml
- filename: telerivet-com-scheduledmessage-api-openapi.yml
  format: yaml
  label: Telerivet Scheduled Message API
  slug: telerivet-com-scheduledmessage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-scheduledmessage-api-openapi.yml
- filename: telerivet-com-service-api-openapi.yml
  format: yaml
  label: Telerivet Service API
  slug: telerivet-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-service-api-openapi.yml
- filename: telerivet-com-solution-api-openapi.yml
  format: yaml
  label: Telerivet Solution API
  slug: telerivet-com-solution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-solution-api-openapi.yml
- filename: telerivet-com-storedfile-api-openapi.yml
  format: yaml
  label: Telerivet Stored File API
  slug: telerivet-com-storedfile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-storedfile-api-openapi.yml
- filename: telerivet-com-task-api-openapi.yml
  format: yaml
  label: Telerivet Task API
  slug: telerivet-com-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-task-api-openapi.yml
- filename: telerivet-com-webhook-api-openapi.yml
  format: yaml
  label: Telerivet Webhook API
  slug: telerivet-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-webhook-api-openapi.yml
- filename: telerivet-com-webhooks-api-openapi.yml
  format: yaml
  label: Telerivet Webhooks API
  slug: telerivet-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Telerivet Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- deviceAuthorization
overview: Telerivet secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and deviceAuthorization flow(s).
provider_name: Telerivet
provider_slug: telerivet-com
scheme_count: 2
schemes:
- description: API key as username, password ignored
  name: basicAuth
  scheme: basic
  sources:
  - openapi/telerivet-com-openapi.json
  type: http
- description: OAuth 2.0 authorization. Tokens can be scoped to specific permissions and optionally restricted to a single organization.
  flows:
  - authorizationUrl: https://telerivet.com/oauth/authorize
    flow: authorizationCode
    scopes: 18
    tokenUrl: https://api.telerivet.com/oauth/token
  - flow: deviceAuthorization
    scopes: 18
    tokenUrl: https://api.telerivet.com/oauth/token
  name: oauth2
  sources:
  - openapi/telerivet-com-openapi.json
  type: oauth2
slug: telerivet-com-authentication
source_filename: telerivet-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/telerivet-com-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  - deviceAuthorization\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  description: API key as username, password ignored\n  sources:\n  - openapi/telerivet-com-openapi.json\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://telerivet.com/oauth/authorize\n    tokenUrl: https://api.telerivet.com/oauth/token\n    scopes: 18\n  - flow: deviceAuthorization\n    tokenUrl: https://api.telerivet.com/oauth/token\n    scopes: 18\n  description: OAuth 2.0 authorization. Tokens can be scoped to specific permissions and optionally\n    restricted to a single organization.\n  sources:\n  - openapi/telerivet-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/telerivet-com/authentication/telerivet-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Messaging
- Communications
- Mobile
- Platform
---
