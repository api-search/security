---
anonymous_access: false
api_key_in: []
api_specs:
- filename: socialync-io-analytics-api-openapi.yml
  format: yaml
  label: Socialync Analytics API
  slug: socialync-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-analytics-api-openapi.yml
- filename: socialync-io-connections-api-openapi.yml
  format: yaml
  label: Socialync Connections API
  slug: socialync-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-connections-api-openapi.yml
- filename: socialync-io-drafts-api-openapi.yml
  format: yaml
  label: Socialync Drafts API
  slug: socialync-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-drafts-api-openapi.yml
- filename: socialync-io-me-api-openapi.yml
  format: yaml
  label: Socialync Me API
  slug: socialync-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-me-api-openapi.yml
- filename: socialync-io-media-api-openapi.yml
  format: yaml
  label: Socialync Media API
  slug: socialync-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-media-api-openapi.yml
- filename: socialync-io-posts-api-openapi.yml
  format: yaml
  label: Socialync Posts API
  slug: socialync-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-posts-api-openapi.yml
- filename: socialync-io-profiles-api-openapi.yml
  format: yaml
  label: Socialync Profiles API
  slug: socialync-io-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-profiles-api-openapi.yml
auth_types: []
description: Authentication methods published for Socialync
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Socialync Authentication
name_suffix: Authentication
oauth_flows: []
overview: Socialync declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Socialync
provider_slug: socialync-io
scheme_count: 2
schemes:
- authorize_url: https://www.socialync.io/oauth/authorize
  evidence: '"grant_types_supported":["authorization_code","refresh_token"]'
  flows:
  - authorization_code
  how_to_obtain: Obtain an authorization code via the authorization endpoint and exchange it for a token at the token endpoint.
  name: Socialync OAuth
  scopes:
  - mcp:*
  type: oauth2
- evidence: '"Send it as a bearer token."'
  header: Authorization
  how_to_obtain: Create a key on the API keys page in the Socialync dashboard and use it as a Bearer token in the Authorization header.
  name: Socialync API Key
  type: http-bearer
slug: socialync-io-authentication
source_filename: socialync-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.socialync.io/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.socialync.io/.well-known/oauth-authorization-server\nsources:\n- https://www.socialync.io/.well-known/oauth-authorization-server\n- https://www.socialync.io/blog/automatic-cross-posting-setup-guide-2026.md\n- https://www.socialync.io/developers/api\ndescription: Authentication methods published for Socialync\nschemes:\n- type: oauth2\n  name: Socialync OAuth\n  evidence: '\"grant_types_supported\":[\"authorization_code\",\"refresh_token\"]'\n  flows:\n  - authorization_code\n  authorize_url: https://www.socialync.io/oauth/authorize\n  scopes:\n  - mcp:*\n  how_to_obtain: Obtain an authorization code via the authorization endpoint and exchange it for a token at the token endpoint.\n- type: http-bearer\n  name: Socialync API Key\n  evidence: '\"Send it as a bearer token.\"'\n  header: Authorization\n  how_to_obtain: Create a key on the API keys page in the Socialync dashboard\
  \ and use it as a Bearer token in the Authorization header.\ndocs: https://www.socialync.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/socialync-io/authentication/socialync-io-authentication.yml
summary_line: 2 schemes
tags:
- Social Media
- Automation
- Scheduling
- Artificial Intelligence
- Marketing
---
