---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: portamora-app-admin-api-openapi.yml
  format: yaml
  label: Portamora Admin API
  slug: portamora-app-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-admin-api-openapi.yml
- filename: portamora-app-auth-api-openapi.yml
  format: yaml
  label: Portamora Auth API
  slug: portamora-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-auth-api-openapi.yml
- filename: portamora-app-comments-api-openapi.yml
  format: yaml
  label: Portamora Comments API
  slug: portamora-app-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-comments-api-openapi.yml
- filename: portamora-app-community-api-openapi.yml
  format: yaml
  label: Portamora Community API
  slug: portamora-app-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-community-api-openapi.yml
- filename: portamora-app-dashboard-api-openapi.yml
  format: yaml
  label: Portamora Dashboard API
  slug: portamora-app-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-dashboard-api-openapi.yml
- filename: portamora-app-images-api-openapi.yml
  format: yaml
  label: Portamora Images API
  slug: portamora-app-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-images-api-openapi.yml
- filename: portamora-app-me-api-openapi.yml
  format: yaml
  label: Portamora Me API
  slug: portamora-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-me-api-openapi.yml
- filename: portamora-app-mod-api-openapi.yml
  format: yaml
  label: Portamora Mod API
  slug: portamora-app-mod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-mod-api-openapi.yml
- filename: portamora-app-notices-api-openapi.yml
  format: yaml
  label: Portamora Notices API
  slug: portamora-app-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-notices-api-openapi.yml
- filename: portamora-app-reports-api-openapi.yml
  format: yaml
  label: Portamora Reports API
  slug: portamora-app-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-reports-api-openapi.yml
- filename: portamora-app-uploads-api-openapi.yml
  format: yaml
  label: Portamora Uploads API
  slug: portamora-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-uploads-api-openapi.yml
- filename: portamora-app-users-api-openapi.yml
  format: yaml
  label: Portamora Users API
  slug: portamora-app-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-users-api-openapi.yml
- filename: portamora-app-versions-api-openapi.yml
  format: yaml
  label: Portamora Versions API
  slug: portamora-app-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-versions-api-openapi.yml
- filename: portamora-app-worlds-api-openapi.yml
  format: yaml
  label: Portamora Worlds API
  slug: portamora-app-worlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-worlds-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Portamora Authentication
name_suffix: Authentication
oauth_flows: []
overview: Portamora secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Portamora
provider_slug: portamora-app
scheme_count: 2
schemes:
- in: cookie
  name: session
  parameter: __Host-session
  sources:
  - openapi/portamora-app-openapi.yml
  type: apiKey
- description: A personal access token shown once in Settings. Scopes and ownership are checked per operation.
  name: bearer
  scheme: bearer
  sources:
  - openapi/portamora-app-openapi.yml
  type: http
slug: portamora-app-authentication
source_filename: portamora-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/portamora-app-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: session\n  type: apiKey\n  in: cookie\n  parameter: __Host-session\n  sources:\n  - openapi/portamora-app-openapi.yml\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A personal access token shown once in Settings. Scopes and ownership are checked\n    per operation.\n  sources:\n  - openapi/portamora-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/portamora-app/authentication/portamora-app-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- 3D
- Artificial Intelligence
- Immersive
- Platform
- Visualization
---
