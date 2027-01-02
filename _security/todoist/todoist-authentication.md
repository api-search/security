---
anonymous_access: false
api_key_in: []
api_specs:
- filename: todoist-comments-api-openapi.yml
  format: yaml
  label: Todoist Comments API
  slug: todoist-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-comments-api-openapi.yml
- filename: todoist-labels-api-openapi.yml
  format: yaml
  label: Todoist Labels API
  slug: todoist-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-labels-api-openapi.yml
- filename: todoist-projects-api-openapi.yml
  format: yaml
  label: Todoist Projects API
  slug: todoist-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-projects-api-openapi.yml
- filename: todoist-reminders-api-openapi.yml
  format: yaml
  label: Todoist Reminders API
  slug: todoist-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-reminders-api-openapi.yml
- filename: todoist-sections-api-openapi.yml
  format: yaml
  label: Todoist Sections API
  slug: todoist-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-sections-api-openapi.yml
- filename: todoist-sync-api-openapi.yml
  format: yaml
  label: Todoist Sync API
  slug: todoist-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-sync-api-openapi.yml
- filename: todoist-tasks-api-openapi.yml
  format: yaml
  label: Todoist Tasks API
  slug: todoist-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-tasks-api-openapi.yml
- filename: todoist-user-api-openapi.yml
  format: yaml
  label: Todoist User API
  slug: todoist-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-user-api-openapi.yml
- filename: todoist-workspaces-api-openapi.yml
  format: yaml
  label: Todoist Workspaces API
  slug: todoist-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-workspaces-api-openapi.yml
- filename: todoist-activity-api-openapi.yml
  format: yaml
  label: Todoist Activity API
  slug: todoist-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-activity-api-openapi.yml
- filename: todoist-authorization-api-openapi.yml
  format: yaml
  label: Todoist Authorization API
  slug: todoist-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-authorization-api-openapi.yml
- filename: todoist-backups-api-openapi.yml
  format: yaml
  label: Todoist Backups API
  slug: todoist-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-backups-api-openapi.yml
- filename: todoist-billing-api-openapi.yml
  format: yaml
  label: Todoist Billing API
  slug: todoist-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-billing-api-openapi.yml
- filename: todoist-emails-api-openapi.yml
  format: yaml
  label: Todoist Emails API
  slug: todoist-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-emails-api-openapi.yml
- filename: todoist-filters-api-openapi.yml
  format: yaml
  label: Todoist Filters API
  slug: todoist-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-filters-api-openapi.yml
- filename: todoist-folders-api-openapi.yml
  format: yaml
  label: Todoist Folders API
  slug: todoist-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-folders-api-openapi.yml
- filename: todoist-ids-api-openapi.yml
  format: yaml
  label: Todoist IDs API
  slug: todoist-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-ids-api-openapi.yml
- filename: todoist-location-reminders-api-openapi.yml
  format: yaml
  label: Todoist Location reminders API
  slug: todoist-location-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-location-reminders-api-openapi.yml
- filename: todoist-templates-api-openapi.yml
  format: yaml
  label: Todoist Templates API
  slug: todoist-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-templates-api-openapi.yml
- filename: todoist-uploads-api-openapi.yml
  format: yaml
  label: Todoist Uploads API
  slug: todoist-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-uploads-api-openapi.yml
- filename: todoist-workspace-api-openapi.yml
  format: yaml
  label: Todoist Workspace API
  slug: todoist-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todoist/openapi/todoist-workspace-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Todoist Authentication
name_suffix: Authentication
oauth_flows: []
overview: Todoist secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Todoist
provider_slug: todoist
scheme_count: 1
schemes:
- description: Personal API token or OAuth 2.0 access token
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/todoist-openapi.yml
  type: http
slug: todoist-authentication
source_filename: todoist-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/todoist-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Personal API token or OAuth 2.0 access token\n  sources:\n  - openapi/todoist-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/todoist/authentication/todoist-authentication.yml
summary_line: http · 1 scheme
tags:
- Productivity
- Task
- To-Do
- Task Management
- Collaboration
---
