---
anonymous_access: false
api_key_in: []
api_specs:
- filename: snapvisor-io-analytics-api-openapi.yml
  format: yaml
  label: Snapvisor Analytics API
  slug: snapvisor-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-analytics-api-openapi.yml
- filename: snapvisor-io-authentication-api-openapi.yml
  format: yaml
  label: Snapvisor Authentication API
  slug: snapvisor-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-authentication-api-openapi.yml
- filename: snapvisor-io-automations-api-openapi.yml
  format: yaml
  label: Snapvisor Automations API
  slug: snapvisor-io-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-automations-api-openapi.yml
- filename: snapvisor-io-billing-api-openapi.yml
  format: yaml
  label: Snapvisor Billing API
  slug: snapvisor-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-billing-api-openapi.yml
- filename: snapvisor-io-builds-api-openapi.yml
  format: yaml
  label: Snapvisor Builds API
  slug: snapvisor-io-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-builds-api-openapi.yml
- filename: snapvisor-io-comments-api-openapi.yml
  format: yaml
  label: Snapvisor Comments API
  slug: snapvisor-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-comments-api-openapi.yml
- filename: snapvisor-io-deployments-api-openapi.yml
  format: yaml
  label: Snapvisor Deployments API
  slug: snapvisor-io-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-deployments-api-openapi.yml
- filename: snapvisor-io-free-tools-api-openapi.yml
  format: yaml
  label: Snapvisor Free tools API
  slug: snapvisor-io-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-free-tools-api-openapi.yml
- filename: snapvisor-io-integrations-api-openapi.yml
  format: yaml
  label: Snapvisor Integrations API
  slug: snapvisor-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-integrations-api-openapi.yml
- filename: snapvisor-io-media-api-openapi.yml
  format: yaml
  label: Snapvisor Media API
  slug: snapvisor-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-media-api-openapi.yml
- filename: snapvisor-io-members-api-openapi.yml
  format: yaml
  label: Snapvisor Members API
  slug: snapvisor-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-members-api-openapi.yml
- filename: snapvisor-io-projects-api-openapi.yml
  format: yaml
  label: Snapvisor Projects API
  slug: snapvisor-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-projects-api-openapi.yml
- filename: snapvisor-io-repos-api-openapi.yml
  format: yaml
  label: Snapvisor Repos API
  slug: snapvisor-io-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-repos-api-openapi.yml
- filename: snapvisor-io-reviews-api-openapi.yml
  format: yaml
  label: Snapvisor Reviews API
  slug: snapvisor-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-reviews-api-openapi.yml
- filename: snapvisor-io-support-api-openapi.yml
  format: yaml
  label: Snapvisor Support API
  slug: snapvisor-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-support-api-openapi.yml
- filename: snapvisor-io-teams-api-openapi.yml
  format: yaml
  label: Snapvisor Teams API
  slug: snapvisor-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-teams-api-openapi.yml
- filename: snapvisor-io-tests-api-openapi.yml
  format: yaml
  label: Snapvisor Tests API
  slug: snapvisor-io-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-tests-api-openapi.yml
- filename: snapvisor-io-users-api-openapi.yml
  format: yaml
  label: Snapvisor Users API
  slug: snapvisor-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-users-api-openapi.yml
auth_types: []
description: Authentication schemes published for Snapvisor
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Snapvisor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Snapvisor declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Snapvisor
provider_slug: snapvisor-io
scheme_count: 1
schemes:
- evidence: 'Authenticate with a bearer token in the Authorization header:'
  header: Authorization
  how_to_obtain: Personal access token — create one with the create_api_key tool, or under Settings → Tokens. OAuth access token — issued to applications and AI agents through the OAuth 2.1 flow described in the MCP server guide.
  location: header
  name: Bearer token
  type: http-bearer
slug: snapvisor-io-authentication
source_filename: snapvisor-io-authentication.yml
source_heading: Authentication Profile
source_url: https://snapvisor.io/docs/learn/integrations/github-tokenless-authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://snapvisor.io/docs/learn/integrations/github-tokenless-authentication\nsources:\n- https://snapvisor.io/docs/learn/integrations/github-tokenless-authentication\n- https://snapvisor.io/docs/learn/integrations/github-oidc-authentication\n- https://snapvisor.io/docs/api\n- https://snapvisor.io/docs/tokens\ndescription: Authentication schemes published for Snapvisor\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Authenticate with a bearer token in the Authorization header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Personal access token — create one with the create_api_key tool, or under Settings → Tokens. OAuth access token — issued to applications\n    and AI agents through the OAuth 2.1 flow described in the MCP server guide.\nnote: No other authentication schemes (apiKey, oauth2 flows, http-basic, etc.) are explicitly documented on\
  \ the provided pages.\ndocs: https://snapvisor.io/docs/learn/integrations/github-tokenless-authentication\n"
source_yaml_url: https://artifacts.apis.io/snapvisor-io/authentication/snapvisor-io-authentication.yml
summary_line: 1 scheme
tags:
- Visual Regression
- CI/CD
- Open Source
- Software-as-a-Service
- AI Integration
---
