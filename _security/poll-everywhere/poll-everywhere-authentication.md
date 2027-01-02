---
anonymous_access: false
api_key_in: []
api_specs:
- filename: poll-everywhere-folders-api-openapi.yml
  format: yaml
  label: Poll Everywhere Folders API
  slug: poll-everywhere-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-folders-api-openapi.yml
- filename: poll-everywhere-key-api-openapi.yml
  format: yaml
  label: Poll Everywhere Key API
  slug: poll-everywhere-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-key-api-openapi.yml
- filename: poll-everywhere-participants-api-openapi.yml
  format: yaml
  label: Poll Everywhere Participants API
  slug: poll-everywhere-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-participants-api-openapi.yml
- filename: poll-everywhere-poll-responses-api-openapi.yml
  format: yaml
  label: Poll Everywhere Poll responses API
  slug: poll-everywhere-poll-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-poll-responses-api-openapi.yml
- filename: poll-everywhere-polls-api-openapi.yml
  format: yaml
  label: Poll Everywhere Polls API
  slug: poll-everywhere-polls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-polls-api-openapi.yml
- filename: poll-everywhere-presenters-api-openapi.yml
  format: yaml
  label: Poll Everywhere Presenters API
  slug: poll-everywhere-presenters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-presenters-api-openapi.yml
- filename: poll-everywhere-slides-api-openapi.yml
  format: yaml
  label: Poll Everywhere Slides API
  slug: poll-everywhere-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-slides-api-openapi.yml
- filename: poll-everywhere-survey-responses-api-openapi.yml
  format: yaml
  label: Poll Everywhere Survey responses API
  slug: poll-everywhere-survey-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-survey-responses-api-openapi.yml
- filename: poll-everywhere-surveys-api-openapi.yml
  format: yaml
  label: Poll Everywhere Surveys API
  slug: poll-everywhere-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-surveys-api-openapi.yml
- filename: poll-everywhere-themes-api-openapi.yml
  format: yaml
  label: Poll Everywhere Themes API
  slug: poll-everywhere-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poll-everywhere/openapi/poll-everywhere-themes-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Poll Everywhere Authentication
name_suffix: Authentication
oauth_flows: []
overview: Poll Everywhere secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Poll Everywhere
provider_slug: poll-everywhere
scheme_count: 1
schemes:
- description: An API key from My settings > Developer or Organization settings > Developer.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/poll-everywhere-openapi.yml
  type: http
slug: poll-everywhere-authentication
source_filename: poll-everywhere-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://pe.app/api/guide.md\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: An API key from My settings > Developer or Organization settings > Developer.\n  sources:\n  - openapi/poll-everywhere-openapi.yml\ndocs: https://pe.app/api/guide.md#keys\nkey_prefix: pe_\nkey_types:\n  personal: uses its creator's permissions\n  organization: created by an organization admin; acts for the organization, reads organization reports and exports\npermission_modes:\n- read everything\n- read/write everything\n- selective endpoints\ncontrols:\n- 403 api_disabled when API access is disabled in organization feature settings\n- 403 network_restricted when Allowed networks is on and the request IP is not allowed\n- Keys can expire or be revoked at any time\n"
source_yaml_url: https://artifacts.apis.io/poll-everywhere/authentication/poll-everywhere-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Audience Response
- Live Polling
- Surveys
- Education Technology
- Presentations
- Event
- MCP
---
