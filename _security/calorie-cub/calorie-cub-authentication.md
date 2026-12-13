---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Calorie Cub Authentication
name_suffix: Authentication
oauth_flows: []
overview: Calorie Cub declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Calorie Cub
provider_slug: calorie-cub
scheme_count: 2
schemes:
- authorizationUrl: https://caloriecub.com/api/auth/oauth2/authorize
  flow: authorizationCode
  refreshUrl: https://caloriecub.com/api/auth/oauth2/token
  scopes:
    diary:read: Read diary entries
    diary:write: Write diary entries
    goals:write: Write goals
    library:write: Write to food library
    offline_access: Obtain refresh token
    openid: OpenID Connect identifier
  tokenUrl: https://caloriecub.com/api/auth/oauth2/token
  type: oauth2
- description: Personal API key prefixed with cc_ (64 hex characters)
  in: header
  name: Authorization
  type: apiKey
slug: calorie-cub-authentication
source_filename: calorie-cub-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: searched\nsource: https://caloriecub.com/auth.md\nschemes:\n  - type: oauth2\n    flow: authorizationCode\n    authorizationUrl: https://caloriecub.com/api/auth/oauth2/authorize\n    tokenUrl: https://caloriecub.com/api/auth/oauth2/token\n    refreshUrl: https://caloriecub.com/api/auth/oauth2/token\n    scopes:\n      diary:read: Read diary entries\n      diary:write: Write diary entries\n      library:write: Write to food library\n      goals:write: Write goals\n      openid: OpenID Connect identifier\n      offline_access: Obtain refresh token\n  - type: apiKey\n    name: Authorization\n    in: header\n    description: Personal API key prefixed with cc_ (64 hex characters)\n"
source_yaml_url: https://artifacts.apis.io/calorie-cub/authentication/calorie-cub-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Nutrition
- Health
- MCP
---
