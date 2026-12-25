---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: byebugs-io-issues-api-openapi.yml
  format: yaml
  label: ByeBugs Issues API
  slug: byebugs-io-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byebugs-io/openapi/byebugs-io-issues-api-openapi.yml
- filename: byebugs-io-members-api-openapi.yml
  format: yaml
  label: ByeBugs Members API
  slug: byebugs-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byebugs-io/openapi/byebugs-io-members-api-openapi.yml
- filename: byebugs-io-organization-api-openapi.yml
  format: yaml
  label: ByeBugs Organization API
  slug: byebugs-io-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byebugs-io/openapi/byebugs-io-organization-api-openapi.yml
- filename: byebugs-io-projects-api-openapi.yml
  format: yaml
  label: ByeBugs Projects API
  slug: byebugs-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byebugs-io/openapi/byebugs-io-projects-api-openapi.yml
- filename: byebugs-io-teams-api-openapi.yml
  format: yaml
  label: ByeBugs Teams API
  slug: byebugs-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byebugs-io/openapi/byebugs-io-teams-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ByeBugs Authentication
name_suffix: Authentication
oauth_flows: []
overview: ByeBugs secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ByeBugs
provider_slug: byebugs-io
scheme_count: 1
schemes:
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/byebugs-io-openapi.yml
  type: apiKey
slug: byebugs-io-authentication
source_filename: byebugs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://byebugs.io/agents\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/byebugs-io-openapi.yml\ndocs: https://byebugs.io/agents\nroles_note: 'API keys belong to the organization and give access to every project of it. A key without any role reads; roles\n  grant writes. The MCP server accepts only API keys in a header: \"The clients that can only sign in with OAuth are not supported\n  yet.\"'\nkey_roles:\n- role: issue.comment\n  operations:\n  - issues_comment_create\n  - issues_comment_remove\n  - issues_comment_update\n- role: issue.update\n  operations:\n  - issues_bulk_update\n  - issues_merge\n  - issues_update\n  - issues_share_remove\n  - issues_share_create\n  - issues_suggestion_create\n- role: issue.delete\n  operations:\n  - issues_remove\n- role: project.manage\n  operations:\n  - projects_create\n\
  \  - projects_remove\n  - projects_update\n  - projects_delivery_methods_create\n  - projects_delivery_methods_remove\n  - projects_delivery_methods_update\n  - projects_delivery_methods_test\n  - projects_keys_create\n  - projects_keys_remove\n  - projects_keys_update\n- role: release.manage\n  operations:\n  - projects_releases_create\n  - projects_releases_remove\n- role: team.manage\n  operations:\n  - teams_create\n  - teams_remove\n  - teams_update\n  - teams_link_remove\n  - teams_link_add\n- role: organization.update\n  operations:\n  - organization_update\nkey_roles_source: 'https://api.byebugs.io/openapi.json (Required role: lines in operation descriptions)'\n"
source_yaml_url: https://artifacts.apis.io/byebugs-io/authentication/byebugs-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Error Tracking
- Monitoring
- Observability
- Sentry Compatible
- Debugging
- MCP
- AI Agents
---
