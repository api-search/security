---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cisco-collaboration-hybrid-solutions-admin-api-openapi.yml
  format: yaml
  label: Webex Hybrid Services API
  slug: webex-hybrid-services
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-devices-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Devices API
  slug: cisco-collaboration-hybrid-solutions-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-devices-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-memberships-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Memberships API
  slug: cisco-collaboration-hybrid-solutions-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-memberships-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-messages-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Messages API
  slug: cisco-collaboration-hybrid-solutions-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-messages-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-rooms-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Rooms API
  slug: cisco-collaboration-hybrid-solutions-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-rooms-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-teams-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Teams API
  slug: cisco-collaboration-hybrid-solutions-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-teams-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-webhooks-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Webhooks API
  slug: cisco-collaboration-hybrid-solutions-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Cisco Collaboration Hybrid Solutions Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Cisco Collaboration Hybrid Solutions secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Cisco Collaboration Hybrid Solutions
provider_slug: cisco-collaboration-hybrid-solutions
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: e.g. Bearer YOUR_AUTHORIZATION_TOKEN
  name: bearer-key
  scheme: bearer
  sources:
  - openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml
  - openapi/cisco-collaboration-hybrid-solutions-devices-api-openapi.yml
  - openapi/cisco-collaboration-hybrid-solutions-memberships-api-openapi.yml
  - openapi/cisco-collaboration-hybrid-solutions-messages-api-openapi.yml
  - openapi/cisco-collaboration-hybrid-solutions-rooms-api-openapi.yml
  - openapi/cisco-collaboration-hybrid-solutions-teams-api-openapi.yml
  - openapi/cisco-collaboration-hybrid-solutions-webhooks-api-openapi.yml
  type: http
- flows:
  - authorizationUrl: /
    flow: authorizationCode
    scopes: 0
    tokenUrl: /
  name: oauth2
  sources:
  - openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml
  type: oauth2
slug: cisco-collaboration-hybrid-solutions-authentication
source_filename: cisco-collaboration-hybrid-solutions-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml, openapi/cisco-collaboration-hybrid-solutions-devices-api-openapi.yml,\n  openapi/cisco-collaboration-hybrid-solutions-memberships-api-openapi.yml, openapi/cisco-collaboration-hybrid-solutions-messages-api-openapi.yml,\n  openapi/cisco-collaboration-hybrid-solutions-rooms-api-openapi.yml, openapi/cisco-collaboration-hybrid-solutions-teams-api-openapi.yml,\n  openapi/cisco-collaboration-hybrid-solutions-webhooks-api-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearer-key\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: e.g. Bearer YOUR_AUTHORIZATION_TOKEN\n  sources:\n  - openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml\n  - openapi/cisco-collaboration-hybrid-solutions-devices-api-openapi.yml\n  - openapi/cisco-collaboration-hybrid-solutions-memberships-api-openapi.yml\n\
  \  - openapi/cisco-collaboration-hybrid-solutions-messages-api-openapi.yml\n  - openapi/cisco-collaboration-hybrid-solutions-rooms-api-openapi.yml\n  - openapi/cisco-collaboration-hybrid-solutions-teams-api-openapi.yml\n  - openapi/cisco-collaboration-hybrid-solutions-webhooks-api-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /\n    tokenUrl: /\n    scopes: 0\n  sources:\n  - openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/authentication/cisco-collaboration-hybrid-solutions-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Calling
- Collaboration
- Hybrid Cloud
- Meetings
- Messaging
- Unified Communications
- Webex
---
