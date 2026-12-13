---
anonymous_access: false
api_key_in: []
api_specs:
- filename: warplink-app-agent-sign-up-api-openapi.yml
  format: yaml
  label: WarpLink Agent sign-up API
  slug: warplink-app-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-agent-sign-up-api-openapi.yml
- filename: warplink-app-analytics-api-openapi.yml
  format: yaml
  label: WarpLink Analytics API
  slug: warplink-app-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-analytics-api-openapi.yml
- filename: warplink-app-apps-api-openapi.yml
  format: yaml
  label: WarpLink Apps API
  slug: warplink-app-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-apps-api-openapi.yml
- filename: warplink-app-attribution-api-openapi.yml
  format: yaml
  label: WarpLink Attribution API
  slug: warplink-app-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-attribution-api-openapi.yml
- filename: warplink-app-domains-api-openapi.yml
  format: yaml
  label: WarpLink Domains API
  slug: warplink-app-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-domains-api-openapi.yml
- filename: warplink-app-exports-api-openapi.yml
  format: yaml
  label: WarpLink Exports API
  slug: warplink-app-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-exports-api-openapi.yml
- filename: warplink-app-installs-api-openapi.yml
  format: yaml
  label: WarpLink Installs API
  slug: warplink-app-installs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-installs-api-openapi.yml
- filename: warplink-app-invitations-api-openapi.yml
  format: yaml
  label: WarpLink Invitations API
  slug: warplink-app-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-invitations-api-openapi.yml
- filename: warplink-app-keys-api-openapi.yml
  format: yaml
  label: WarpLink Keys API
  slug: warplink-app-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-keys-api-openapi.yml
- filename: warplink-app-links-api-openapi.yml
  format: yaml
  label: WarpLink Links API
  slug: warplink-app-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-links-api-openapi.yml
- filename: warplink-app-organizations-api-openapi.yml
  format: yaml
  label: WarpLink Organizations API
  slug: warplink-app-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-organizations-api-openapi.yml
- filename: warplink-app-referrals-api-openapi.yml
  format: yaml
  label: WarpLink Referrals API
  slug: warplink-app-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-referrals-api-openapi.yml
- filename: warplink-app-sdk-api-openapi.yml
  format: yaml
  label: WarpLink SDK API
  slug: warplink-app-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-sdk-api-openapi.yml
- filename: warplink-app-webhooks-api-openapi.yml
  format: yaml
  label: WarpLink Webhooks API
  slug: warplink-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-webhooks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: WarpLink Authentication
name_suffix: Authentication
oauth_flows: []
overview: WarpLink declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: WarpLink
provider_slug: warplink-app
scheme_count: 1
schemes:
- evidence: All WarpLink API requests require authentication via Bearer token.
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
slug: warplink-app-authentication
source_filename: warplink-app-authentication.yml
source_heading: Authentication Profile
source_url: https://warplink.app/docs/authentication
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://warplink.app/docs/authentication\nsources:\n- https://warplink.app/docs/authentication\n- https://warplink.app/docs/api/keys\n- https://warplink.app/use-cases/invite-friends-onboarding\n- https://warplink.app/use-cases/deferred-onboarding\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: All WarpLink API requests require authentication via Bearer token.\n  location: header\n  header: Authorization\ndocs: https://warplink.app/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/warplink-app/authentication/warplink-app-authentication.yml
summary_line: 1 scheme
tags:
- Mobile
- Deep Linking
- Attribution
- Analytics
- SDK
---
