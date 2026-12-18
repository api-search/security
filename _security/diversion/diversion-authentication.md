---
anonymous_access: false
api_key_in: []
api_specs:
- filename: diversion-analytics-api-openapi.yml
  format: yaml
  label: Diversion Analytics API
  slug: diversion-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-analytics-api-openapi.yml
- filename: diversion-authentication-api-openapi.yml
  format: yaml
  label: Diversion Authentication API
  slug: diversion-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-authentication-api-openapi.yml
- filename: diversion-collaborators-api-openapi.yml
  format: yaml
  label: Diversion Collaborators API
  slug: diversion-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-collaborators-api-openapi.yml
- filename: diversion-debug-api-openapi.yml
  format: yaml
  label: Diversion Debug API
  slug: diversion-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-debug-api-openapi.yml
- filename: diversion-file-mutation-api-openapi.yml
  format: yaml
  label: Diversion File Mutation API
  slug: diversion-file-mutation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-file-mutation-api-openapi.yml
- filename: diversion-github-app-integration-api-openapi.yml
  format: yaml
  label: Diversion Github App Integration API
  slug: diversion-github-app-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-github-app-integration-api-openapi.yml
- filename: diversion-repository-branch-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Branch Manipulation API
  slug: diversion-repository-branch-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-branch-manipulation-api-openapi.yml
- filename: diversion-repository-commit-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Commit Manipulation API
  slug: diversion-repository-commit-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-commit-manipulation-api-openapi.yml
- filename: diversion-repository-content-comparison-api-openapi.yml
  format: yaml
  label: Diversion Repository Content Comparison API
  slug: diversion-repository-content-comparison-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-content-comparison-api-openapi.yml
- filename: diversion-repository-management-api-openapi.yml
  format: yaml
  label: Diversion Repository Management API
  slug: diversion-repository-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-management-api-openapi.yml
- filename: diversion-repository-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Manipulation API
  slug: diversion-repository-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-manipulation-api-openapi.yml
- filename: diversion-repository-merge-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Merge Manipulation API
  slug: diversion-repository-merge-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-merge-manipulation-api-openapi.yml
- filename: diversion-repository-shelves-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Shelves Manipulation API
  slug: diversion-repository-shelves-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-shelves-manipulation-api-openapi.yml
- filename: diversion-repository-tag-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Tag Manipulation API
  slug: diversion-repository-tag-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-tag-manipulation-api-openapi.yml
- filename: diversion-repository-workspace-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Workspace Manipulation API
  slug: diversion-repository-workspace-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-workspace-manipulation-api-openapi.yml
- filename: diversion-support-api-openapi.yml
  format: yaml
  label: Diversion Support API
  slug: diversion-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-support-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Diversion Authentication
name_suffix: Authentication
oauth_flows:
- implicit
overview: Diversion secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the implicit flow(s).
provider_name: Diversion
provider_slug: diversion
scheme_count: 1
schemes:
- description: This API uses OAuth 2 with the implicit grant flow
  flows:
  - authorizationUrl: https://auth.diversion.dev/oauth2/authorize
    flow: implicit
    scopes: 3
  name: OAuth2
  sources:
  - openapi/diversion-core-api-openapi.yml
  type: oauth2
slug: diversion-authentication
source_filename: diversion-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/diversion-core-api-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - implicit\nschemes:\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: implicit\n    authorizationUrl: https://auth.diversion.dev/oauth2/authorize\n    scopes: 3\n  description: This API uses OAuth 2 with the implicit grant flow\n  sources:\n  - openapi/diversion-core-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/diversion/authentication/diversion-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Version Control
- Game Development
- Developer Tools
- Source Control
- Unreal Engine
- Unity
- Cloud
---
