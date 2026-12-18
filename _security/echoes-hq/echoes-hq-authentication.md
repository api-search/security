---
anonymous_access: false
api_key_in: []
api_specs:
- filename: echoes-hq-deployments-api-openapi.yml
  format: yaml
  label: Echoes HQ Deployments API
  slug: echoes-hq-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoes-hq/openapi/echoes-hq-deployments-api-openapi.yml
- filename: echoes-hq-efforts-api-openapi.yml
  format: yaml
  label: Echoes HQ Efforts API
  slug: echoes-hq-efforts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoes-hq/openapi/echoes-hq-efforts-api-openapi.yml
- filename: echoes-hq-incidents-api-openapi.yml
  format: yaml
  label: Echoes HQ Incidents API
  slug: echoes-hq-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoes-hq/openapi/echoes-hq-incidents-api-openapi.yml
- filename: echoes-hq-status-api-openapi.yml
  format: yaml
  label: Echoes HQ Status API
  slug: echoes-hq-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoes-hq/openapi/echoes-hq-status-api-openapi.yml
- filename: echoes-hq-teams-api-openapi.yml
  format: yaml
  label: Echoes HQ Teams API
  slug: echoes-hq-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoes-hq/openapi/echoes-hq-teams-api-openapi.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Echoes HQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: Echoes HQ secures its APIs with http and apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Echoes HQ
provider_slug: echoes-hq
scheme_count: 2
schemes:
- description: 'API key sent as Authorization: Bearer YOUR_API_KEY header'
  name: API Key
  scheme: bearer
  sources:
  - openapi/echoes-hq-delivery-openapi.yml
  - openapi/echoes-hq-deployments-openapi.yml
  - openapi/echoes-hq-efforts-openapi.yml
  - openapi/echoes-hq-incidents-openapi.yml
  - openapi/echoes-hq-teams-openapi.yml
  type: http
- description: 'Documented alternative: query parameter apikey=YOUR_API_KEY. Not declared in the OpenAPI securitySchemes.'
  in: query
  name: API Key (query)
  parameter: apikey
  sources:
  - https://docs.echoeshq.com/api-authentication
  type: apiKey
slug: echoes-hq-authentication
source_filename: echoes-hq-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.echoeshq.com/api-authentication; openapi/echoes-hq-delivery-openapi.yml,\n  openapi/echoes-hq-deployments-openapi.yml, openapi/echoes-hq-efforts-openapi.yml,\n  openapi/echoes-hq-incidents-openapi.yml, openapi/echoes-hq-teams-openapi.yml\nsummary:\n  types:\n  - http\n  - apiKey\nschemes:\n- name: API Key\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/echoes-hq-delivery-openapi.yml\n  - openapi/echoes-hq-deployments-openapi.yml\n  - openapi/echoes-hq-efforts-openapi.yml\n  - openapi/echoes-hq-incidents-openapi.yml\n  - openapi/echoes-hq-teams-openapi.yml\n  description: 'API key sent as Authorization: Bearer YOUR_API_KEY header'\n- name: API Key (query)\n  type: apiKey\n  in: query\n  parameter: apikey\n  description: 'Documented alternative: query parameter apikey=YOUR_API_KEY. Not declared\n    in the OpenAPI securitySchemes.'\n  sources:\n  - https://docs.echoeshq.com/api-authentication\ndocs: https://docs.echoeshq.com/api-authentication\n\
  key_management: API keys are created, edited and deleted under Security in the Echoes\n  app; no scopes or OAuth are documented.\n"
source_yaml_url: https://artifacts.apis.io/echoes-hq/authentication/echoes-hq-authentication.yml
summary_line: http/apiKey · 2 schemes
tags:
- Company
- Engineering Analytics
- Engineering Management
- Developer Productivity
- DevOps
- Y Combinator
---
