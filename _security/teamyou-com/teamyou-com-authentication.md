---
anonymous_access: false
api_key_in: []
api_specs:
- filename: teamyou-com-agent-drive-api-openapi.yml
  format: yaml
  label: TeamYou Agent Drive API
  slug: teamyou-com-agent-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-agent-drive-api-openapi.yml
- filename: teamyou-com-agent-drive-deprecated-paths-api-openapi.yml
  format: yaml
  label: TeamYou Agent Drive (deprecated paths) API
  slug: teamyou-com-agent-drive-deprecated-paths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-agent-drive-deprecated-paths-api-openapi.yml
- filename: teamyou-com-agents-api-openapi.yml
  format: yaml
  label: TeamYou Agents API
  slug: teamyou-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-agents-api-openapi.yml
- filename: teamyou-com-areas-api-openapi.yml
  format: yaml
  label: TeamYou Areas API
  slug: teamyou-com-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-areas-api-openapi.yml
- filename: teamyou-com-check-in-api-openapi.yml
  format: yaml
  label: TeamYou Check In API
  slug: teamyou-com-check-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-check-in-api-openapi.yml
- filename: teamyou-com-details-api-openapi.yml
  format: yaml
  label: TeamYou Details API
  slug: teamyou-com-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-details-api-openapi.yml
- filename: teamyou-com-discovery-api-openapi.yml
  format: yaml
  label: TeamYou Discovery API
  slug: teamyou-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-discovery-api-openapi.yml
- filename: teamyou-com-edges-api-openapi.yml
  format: yaml
  label: TeamYou Edges API
  slug: teamyou-com-edges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-edges-api-openapi.yml
- filename: teamyou-com-history-api-openapi.yml
  format: yaml
  label: TeamYou History API
  slug: teamyou-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-history-api-openapi.yml
- filename: teamyou-com-instructions-api-openapi.yml
  format: yaml
  label: TeamYou Instructions API
  slug: teamyou-com-instructions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-instructions-api-openapi.yml
- filename: teamyou-com-offers-api-openapi.yml
  format: yaml
  label: TeamYou Offers API
  slug: teamyou-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-offers-api-openapi.yml
- filename: teamyou-com-preferences-api-openapi.yml
  format: yaml
  label: TeamYou Preferences API
  slug: teamyou-com-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-preferences-api-openapi.yml
- filename: teamyou-com-projects-api-openapi.yml
  format: yaml
  label: TeamYou Projects API
  slug: teamyou-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-projects-api-openapi.yml
- filename: teamyou-com-proposals-api-openapi.yml
  format: yaml
  label: TeamYou Proposals API
  slug: teamyou-com-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-proposals-api-openapi.yml
- filename: teamyou-com-routines-api-openapi.yml
  format: yaml
  label: TeamYou Routines API
  slug: teamyou-com-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-routines-api-openapi.yml
- filename: teamyou-com-search-api-openapi.yml
  format: yaml
  label: TeamYou Search API
  slug: teamyou-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-search-api-openapi.yml
- filename: teamyou-com-tasks-api-openapi.yml
  format: yaml
  label: TeamYou Tasks API
  slug: teamyou-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-tasks-api-openapi.yml
- filename: teamyou-com-tasks-deprecated-paths-api-openapi.yml
  format: yaml
  label: TeamYou Tasks (deprecated paths) API
  slug: teamyou-com-tasks-deprecated-paths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-tasks-deprecated-paths-api-openapi.yml
- filename: teamyou-com-topics-api-openapi.yml
  format: yaml
  label: TeamYou Topics API
  slug: teamyou-com-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamyou-com/openapi/teamyou-com-topics-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TeamYou Authentication
name_suffix: Authentication
oauth_flows: []
overview: TeamYou secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TeamYou
provider_slug: teamyou-com
scheme_count: 1
schemes:
- description: 'API key: `Authorization: Bearer ty_<key>`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/teamyou-com-openapi.json
  type: http
slug: teamyou-com-authentication
source_filename: teamyou-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/teamyou-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key: `Authorization: Bearer ty_<key>`.'\n  sources:\n  - openapi/teamyou-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/teamyou-com/authentication/teamyou-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Productivity
- Workspace
- Integration
- Automation
---
