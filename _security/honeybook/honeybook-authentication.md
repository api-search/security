---
anonymous_access: false
api_key_in: []
api_specs:
- filename: honeybook-projects-api-openapi.yml
  format: yaml
  label: HoneyBook Projects API
  slug: honeybook-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-projects-api-openapi.yml
- filename: honeybook-contacts-api-openapi.yml
  format: yaml
  label: HoneyBook Contacts API
  slug: honeybook-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-contacts-api-openapi.yml
- filename: honeybook-pipeline-api-openapi.yml
  format: yaml
  label: HoneyBook Pipeline API
  slug: honeybook-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-pipeline-api-openapi.yml
- filename: honeybook-workspaces-api-openapi.yml
  format: yaml
  label: HoneyBook Workspaces API
  slug: honeybook-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-workspaces-api-openapi.yml
- filename: honeybook-companies-api-openapi.yml
  format: yaml
  label: HoneyBook Companies API
  slug: honeybook-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-companies-api-openapi.yml
- filename: honeybook-event-types-api-openapi.yml
  format: yaml
  label: HoneyBook Event types API
  slug: honeybook-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-event-types-api-openapi.yml
- filename: honeybook-inquiries-api-openapi.yml
  format: yaml
  label: HoneyBook Inquiries API
  slug: honeybook-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-inquiries-api-openapi.yml
- filename: honeybook-projecttypes-api-openapi.yml
  format: yaml
  label: HoneyBook Project Types API
  slug: honeybook-projecttypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-projecttypes-api-openapi.yml
- filename: honeybook-webhooks-api-openapi.yml
  format: yaml
  label: HoneyBook Webhooks API
  slug: honeybook-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-webhooks-api-openapi.yml
- filename: honeybook-custom-fields-api-openapi.yml
  format: yaml
  label: HoneyBook Custom Fields API
  slug: honeybook-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-custom-fields-api-openapi.yml
- filename: honeybook-lead-sources-api-openapi.yml
  format: yaml
  label: HoneyBook Lead Sources API
  slug: honeybook-lead-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-lead-sources-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: HoneyBook Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: HoneyBook secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: HoneyBook
provider_slug: honeybook
scheme_count: 1
schemes:
- description: Third-party integration guides reference OAuth 2.0 against api.honeybook.com, but are inconsistent on the exact token endpoint and grant type and are not independently verifiable. Modeled here as an authorization-code flow with refresh tokens, the most common pattern for a user-data platform of this kind; treat as unverified.
  flows:
  - authorizationUrl: https://api.honeybook.com/oauth/authorize
    flow: authorizationCode
    scopes: 14
    tokenUrl: https://api.honeybook.com/oauth/token
  name: oauth2
  sources:
  - openapi/honeybook-openapi.yml
  type: oauth2
slug: honeybook-authentication
source_filename: honeybook-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/honeybook-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.honeybook.com/oauth/authorize\n    tokenUrl: https://api.honeybook.com/oauth/token\n    scopes: 14\n  description: Third-party integration guides reference OAuth 2.0 against api.honeybook.com,\n    but are inconsistent on the exact token endpoint and grant type and are not independently\n    verifiable. Modeled here as an authorization-code flow with refresh tokens, the most common\n    pattern for a user-data platform of this kind; treat as unverified.\n  sources:\n  - openapi/honeybook-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/honeybook/authentication/honeybook-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- CRM
- Clientflow
- Proposals
- Contracts
- Invoicing
- Payments
- Scheduling
- Creative Entrepreneurs
- Small Business
---
