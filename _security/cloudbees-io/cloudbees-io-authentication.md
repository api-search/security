---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cloudbees-io-component-security-issues-api-openapi.yml
  format: yaml
  label: CloudBees Unify Component Security Issues API
  slug: cloudbees-io-component-security-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-component-security-issues-api-openapi.yml
- filename: cloudbees-io-components-api-openapi.yml
  format: yaml
  label: CloudBees Unify Components API
  slug: cloudbees-io-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-components-api-openapi.yml
- filename: cloudbees-io-edge-runners-api-openapi.yml
  format: yaml
  label: CloudBees Unify Edge runners API
  slug: cloudbees-io-edge-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-edge-runners-api-openapi.yml
- filename: cloudbees-io-environments-api-openapi.yml
  format: yaml
  label: CloudBees Unify Environments API
  slug: cloudbees-io-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-environments-api-openapi.yml
- filename: cloudbees-io-flag-configurations-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flag configurations API
  slug: cloudbees-io-flag-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flag-configurations-api-openapi.yml
- filename: cloudbees-io-flag-custom-properties-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flag custom properties API
  slug: cloudbees-io-flag-custom-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flag-custom-properties-api-openapi.yml
- filename: cloudbees-io-flag-lifecycle-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flag lifecycle API
  slug: cloudbees-io-flag-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flag-lifecycle-api-openapi.yml
- filename: cloudbees-io-flags-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flags API
  slug: cloudbees-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flags-api-openapi.yml
- filename: cloudbees-io-organizations-api-openapi.yml
  format: yaml
  label: CloudBees Unify Organizations API
  slug: cloudbees-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-organizations-api-openapi.yml
- filename: cloudbees-io-runs-api-openapi.yml
  format: yaml
  label: CloudBees Unify Runs API
  slug: cloudbees-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-runs-api-openapi.yml
- filename: cloudbees-io-security-hub-api-openapi.yml
  format: yaml
  label: CloudBees Unify Security Hub API
  slug: cloudbees-io-security-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-security-hub-api-openapi.yml
- filename: cloudbees-io-target-groups-api-openapi.yml
  format: yaml
  label: CloudBees Unify Target groups API
  slug: cloudbees-io-target-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-target-groups-api-openapi.yml
- filename: cloudbees-io-team-memberships-api-openapi.yml
  format: yaml
  label: CloudBees Unify Team Memberships API
  slug: cloudbees-io-team-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-team-memberships-api-openapi.yml
- filename: cloudbees-io-teams-api-openapi.yml
  format: yaml
  label: CloudBees Unify Teams API
  slug: cloudbees-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-teams-api-openapi.yml
- filename: cloudbees-io-users-api-openapi.yml
  format: yaml
  label: CloudBees Unify Users API
  slug: cloudbees-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-users-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CloudBees Unify Authentication
name_suffix: Authentication
oauth_flows: []
overview: CloudBees Unify secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CloudBees Unify
provider_slug: cloudbees-io
scheme_count: 2
schemes:
- description: CloudBees Unify API access token or personal access token
  docs: https://docs.cloudbees.com/docs/cloudbees-unify/latest/platform-administration/explanation/understanding-personal-access-tokens
  name: BearerAuth
  notes: Personal access tokens are time-limited, shown once at generation, carry the full permissions of the generating account across all its organizations, and have no automatic renewal.
  scheme: bearer
  sources:
  - openapi/cloudbees-io-unify-api-openapi.yml
  - openapi/cloudbees-io-unify-beta-api-openapi.yml
  type: http
- applies_to: https://mcp.cloudbees.io/v1/mcp
  authorization_server: https://id.cloudbees.io/realms/cloudbees
  client: pre-registered public client public-mcp-client (no DCR, no CIMD)
  name: MCP OAuth
  protected_resource_metadata: https://mcp.cloudbees.io/.well-known/oauth-protected-resource
  scopes:
  - mcp:unify:connect
  - openid
  - profile
  - email
  type: oauth2
slug: cloudbees-io-authentication
source_filename: cloudbees-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/cloudbees-io-unify-api-openapi.yml\n- openapi/cloudbees-io-unify-beta-api-openapi.yml\n- https://docs.cloudbees.com/docs/cloudbees-unify/latest/platform-administration/explanation/understanding-personal-access-tokens\n- https://docs.cloudbees.com/docs/cloudbees-unify/latest/unify-ai/explanation/understanding-the-mcp-server\ndocs: https://docs.cloudbees.com/docs/cloudbees-unify/latest/platform-administration/explanation/understanding-personal-access-tokens\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: CloudBees Unify API access token or personal access token\n  sources:\n  - openapi/cloudbees-io-unify-api-openapi.yml\n  - openapi/cloudbees-io-unify-beta-api-openapi.yml\n  notes: Personal access tokens are time-limited, shown once at generation, carry the full permissions of the generating account across all its organizations, and have no automatic\
  \ renewal.\n  docs: https://docs.cloudbees.com/docs/cloudbees-unify/latest/platform-administration/explanation/understanding-personal-access-tokens\n- name: MCP OAuth\n  type: oauth2\n  applies_to: https://mcp.cloudbees.io/v1/mcp\n  authorization_server: https://id.cloudbees.io/realms/cloudbees\n  client: pre-registered public client public-mcp-client (no DCR, no CIMD)\n  scopes:\n  - mcp:unify:connect\n  - openid\n  - profile\n  - email\n  protected_resource_metadata: https://mcp.cloudbees.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/cloudbees-io/authentication/cloudbees-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- CI/CD
- DevOps
- Feature Flags
- Application Security
- MCP
- Software Delivery
- Release Orchestration
---
