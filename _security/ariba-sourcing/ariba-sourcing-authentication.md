---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ariba-sourcing-approval-tasks-api-openapi.yml
  format: yaml
  label: Ariba Sourcing Approval Tasks API
  slug: ariba-sourcing-approval-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba-sourcing/openapi/ariba-sourcing-approval-tasks-api-openapi.yml
- filename: ariba-sourcing-documents-api-openapi.yml
  format: yaml
  label: Ariba Sourcing Documents API
  slug: ariba-sourcing-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba-sourcing/openapi/ariba-sourcing-documents-api-openapi.yml
- filename: ariba-sourcing-groups-api-openapi.yml
  format: yaml
  label: Ariba Sourcing Groups API
  slug: ariba-sourcing-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba-sourcing/openapi/ariba-sourcing-groups-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Ariba Sourcing Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Ariba Sourcing secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Ariba Sourcing
provider_slug: ariba-sourcing
scheme_count: 1
schemes:
- description: OAuth 2.0 authentication. Obtain access token from https://api.ariba.com/v2/oauth/token using client credentials.
  flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://api.ariba.com/v2/oauth/token
  name: OAuth2
  sources:
  - openapi/ariba-sourcing-approval-tasks-api-openapi.yml
  - openapi/ariba-sourcing-documents-api-openapi.yml
  - openapi/ariba-sourcing-groups-api-openapi.yml
  type: oauth2
slug: ariba-sourcing-authentication
source_filename: ariba-sourcing-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/ariba-sourcing-approval-tasks-api-openapi.yml, openapi/ariba-sourcing-documents-api-openapi.yml,\n  openapi/ariba-sourcing-groups-api-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.ariba.com/v2/oauth/token\n    scopes: 0\n  description: OAuth 2.0 authentication. Obtain access token from https://api.ariba.com/v2/oauth/token\n    using client credentials.\n  sources:\n  - openapi/ariba-sourcing-approval-tasks-api-openapi.yml\n  - openapi/ariba-sourcing-documents-api-openapi.yml\n  - openapi/ariba-sourcing-groups-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ariba-sourcing/authentication/ariba-sourcing-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Approvals
- Auctions
- B2B
- Contracts
- Procurement
- RFx
- SAP
- Sourcing
- Supplier Management
- Supply Chain
---
