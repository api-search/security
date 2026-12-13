---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xtiles-app-api-versions-controller-api-openapi.yml
  format: yaml
  label: xTiles API Versions Controller API
  slug: xtiles-app-api-versions-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-api-versions-controller-api-openapi.yml
- filename: xtiles-app-collections-controller-api-openapi.yml
  format: yaml
  label: xTiles Collections Controller API
  slug: xtiles-app-collections-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-collections-controller-api-openapi.yml
- filename: xtiles-app-description-controller-api-openapi.yml
  format: yaml
  label: xTiles Description Controller API
  slug: xtiles-app-description-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-description-controller-api-openapi.yml
- filename: xtiles-app-layout-controller-api-openapi.yml
  format: yaml
  label: xTiles Layout Controller API
  slug: xtiles-app-layout-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-layout-controller-api-openapi.yml
- filename: xtiles-app-me-controller-api-openapi.yml
  format: yaml
  label: xTiles Me Controller API
  slug: xtiles-app-me-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-me-controller-api-openapi.yml
- filename: xtiles-app-my-calendar-events-controller-api-openapi.yml
  format: yaml
  label: xTiles My Calendar Events Controller API
  slug: xtiles-app-my-calendar-events-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-my-calendar-events-controller-api-openapi.yml
- filename: xtiles-app-my-planner-controller-v-20260622-api-openapi.yml
  format: yaml
  label: xTiles My Planner Controller V 20260622 API
  slug: xtiles-app-my-planner-controller-v-20260622-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-my-planner-controller-v-20260622-api-openapi.yml
- filename: xtiles-app-my-tasks-controller-v-20260622-api-openapi.yml
  format: yaml
  label: xTiles My Tasks Controller V 20260622 API
  slug: xtiles-app-my-tasks-controller-v-20260622-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-my-tasks-controller-v-20260622-api-openapi.yml
- filename: xtiles-app-project-planner-controller-v-20260622-api-openapi.yml
  format: yaml
  label: xTiles Project Planner Controller V 20260622 API
  slug: xtiles-app-project-planner-controller-v-20260622-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-project-planner-controller-v-20260622-api-openapi.yml
- filename: xtiles-app-projects-controller-v-20260622-api-openapi.yml
  format: yaml
  label: xTiles Projects Controller V 20260622 API
  slug: xtiles-app-projects-controller-v-20260622-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-projects-controller-v-20260622-api-openapi.yml
- filename: xtiles-app-resources-controller-api-openapi.yml
  format: yaml
  label: xTiles Resources Controller API
  slug: xtiles-app-resources-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-resources-controller-api-openapi.yml
- filename: xtiles-app-search-controller-api-openapi.yml
  format: yaml
  label: xTiles Search Controller API
  slug: xtiles-app-search-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-search-controller-api-openapi.yml
- filename: xtiles-app-tables-controller-api-openapi.yml
  format: yaml
  label: xTiles Tables Controller API
  slug: xtiles-app-tables-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-tables-controller-api-openapi.yml
- filename: xtiles-app-tabs-controller-api-openapi.yml
  format: yaml
  label: xTiles Tabs Controller API
  slug: xtiles-app-tabs-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-tabs-controller-api-openapi.yml
- filename: xtiles-app-tile-style-controller-api-openapi.yml
  format: yaml
  label: xTiles Tile Style Controller API
  slug: xtiles-app-tile-style-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-tile-style-controller-api-openapi.yml
- filename: xtiles-app-user-search-controller-api-openapi.yml
  format: yaml
  label: xTiles User Search Controller API
  slug: xtiles-app-user-search-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-user-search-controller-api-openapi.yml
- filename: xtiles-app-views-controller-api-openapi.yml
  format: yaml
  label: xTiles Views Controller API
  slug: xtiles-app-views-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-views-controller-api-openapi.yml
- filename: xtiles-app-workspaces-controller-api-openapi.yml
  format: yaml
  label: xTiles Workspaces Controller API
  slug: xtiles-app-workspaces-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtiles-app/openapi/xtiles-app-workspaces-controller-api-openapi.yml
auth_types: []
description: Authentication methods for xTiles
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: xTiles Authentication
name_suffix: Authentication
oauth_flows: []
overview: xTiles declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: xTiles
provider_slug: xtiles-app
scheme_count: 2
schemes:
- evidence: 'Flow: authorization_code + PKCE (S256), refresh_token'
  flows:
  - authorization_code
  how_to_obtain: Dynamic Client Registration is supported via the registration_endpoint in the AS metadata.
  name: OAuth 2.1 (MCP)
  scopes:
  - openid
  - profile
  - email
  type: oauth2
- evidence: 'The REST API at https://api.xtiles.app/v1 authenticates with Personal Access Tokens (`xt_...`) passed as `Authorization: Bearer <token>`.'
  header: Authorization
  how_to_obtain: Create a Personal Access Token (PAT) in the xTiles dashboard; the token string starts with `xt_`.
  location: header
  name: REST API (PAT)
  type: http-bearer
slug: xtiles-app-authentication
source_filename: xtiles-app-authentication.yml
source_heading: Authentication Profile
source_url: https://xtiles.app/auth.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://xtiles.app/auth.md\nsources:\n- https://xtiles.app/auth.md\ndescription: Authentication methods for xTiles\nschemes:\n- type: oauth2\n  name: OAuth 2.1 (MCP)\n  evidence: 'Flow: authorization_code + PKCE (S256), refresh_token'\n  flows:\n  - authorization_code\n  scopes:\n  - openid\n  - profile\n  - email\n  how_to_obtain: Dynamic Client Registration is supported via the registration_endpoint in the AS metadata.\n- type: http-bearer\n  name: REST API (PAT)\n  evidence: 'The REST API at https://api.xtiles.app/v1 authenticates with Personal Access Tokens (`xt_...`) passed as `Authorization: Bearer <token>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a Personal Access Token (PAT) in the xTiles dashboard; the token string starts with `xt_`.\ndocs: https://xtiles.app/auth.md\n"
source_yaml_url: https://artifacts.apis.io/xtiles-app/authentication/xtiles-app-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Productivity
- Artificial Intelligence
- Collaboration
- Templates
- Visual
---
