---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: tamarind-bio-agent-api-openapi.yml
  format: yaml
  label: Tamarind Bio Agent API
  slug: tamarind-bio-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-agent-api-openapi.yml
- filename: tamarind-bio-assays-api-openapi.yml
  format: yaml
  label: Tamarind Bio Assays API
  slug: tamarind-bio-assays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-assays-api-openapi.yml
- filename: tamarind-bio-custom-tools-api-openapi.yml
  format: yaml
  label: Tamarind Bio Custom Tools API
  slug: tamarind-bio-custom-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-custom-tools-api-openapi.yml
- filename: tamarind-bio-files-api-openapi.yml
  format: yaml
  label: Tamarind Bio Files API
  slug: tamarind-bio-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-files-api-openapi.yml
- filename: tamarind-bio-jobs-api-openapi.yml
  format: yaml
  label: Tamarind Bio Jobs API
  slug: tamarind-bio-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-jobs-api-openapi.yml
- filename: tamarind-bio-jobs-public-api-openapi.yml
  format: yaml
  label: Tamarind Bio Jobs Public API
  slug: tamarind-bio-jobs-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-jobs-public-api-openapi.yml
- filename: tamarind-bio-models-api-openapi.yml
  format: yaml
  label: Tamarind Bio Models API
  slug: tamarind-bio-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-models-api-openapi.yml
- filename: tamarind-bio-molecules-public-api-openapi.yml
  format: yaml
  label: Tamarind Bio Molecules Public API
  slug: tamarind-bio-molecules-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-molecules-public-api-openapi.yml
- filename: tamarind-bio-pipelines-api-openapi.yml
  format: yaml
  label: Tamarind Bio Pipelines API
  slug: tamarind-bio-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-pipelines-api-openapi.yml
- filename: tamarind-bio-pipelines-public-api-openapi.yml
  format: yaml
  label: Tamarind Bio Pipelines Public API
  slug: tamarind-bio-pipelines-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-pipelines-public-api-openapi.yml
- filename: tamarind-bio-projects-api-openapi.yml
  format: yaml
  label: Tamarind Bio Projects API
  slug: tamarind-bio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-projects-api-openapi.yml
- filename: tamarind-bio-results-api-openapi.yml
  format: yaml
  label: Tamarind Bio Results API
  slug: tamarind-bio-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-results-api-openapi.yml
- filename: tamarind-bio-service-accounts-api-openapi.yml
  format: yaml
  label: Tamarind Bio Service accounts API
  slug: tamarind-bio-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-service-accounts-api-openapi.yml
- filename: tamarind-bio-tools-api-openapi.yml
  format: yaml
  label: Tamarind Bio Tools API
  slug: tamarind-bio-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-tools-api-openapi.yml
- filename: tamarind-bio-usage-api-openapi.yml
  format: yaml
  label: Tamarind Bio Usage API
  slug: tamarind-bio-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-usage-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tamarind Bio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tamarind Bio secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Tamarind Bio
provider_slug: tamarind-bio
scheme_count: 2
schemes:
- description: Your Tamarind API key. Create one at https://app.tamarind.bio/api-docs/api-key.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/tamarind-bio-openapi.yml
  type: apiKey
- authorizationUrl: https://clerk.tamarind.bio/oauth/authorize
  flow: authorizationCode
  name: MCP OAuth 2.1
  protected_resource_metadata: https://mcp.tamarind.bio/.well-known/oauth-protected-resource
  scopes:
  - openid
  - email
  - profile
  - offline_access
  sources:
  - https://docs.tamarind.bio/tamarind/mcp-server.md
  - https://mcp.tamarind.bio/.well-known/oauth-protected-resource
  surface: https://mcp.tamarind.bio/mcp
  tokenUrl: https://clerk.tamarind.bio/oauth/token
  type: oauth2
slug: tamarind-bio-authentication
source_filename: tamarind-bio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/tamarind-bio-openapi.yml; https://docs.tamarind.bio/tamarind/mcp-server.md; https://app.tamarind.bio/auth.md\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Your Tamarind API key. Create one at https://app.tamarind.bio/api-docs/api-key.\n  sources:\n  - openapi/tamarind-bio-openapi.yml\n- name: MCP OAuth 2.1\n  type: oauth2\n  surface: https://mcp.tamarind.bio/mcp\n  flow: authorizationCode\n  authorizationUrl: https://clerk.tamarind.bio/oauth/authorize\n  tokenUrl: https://clerk.tamarind.bio/oauth/token\n  scopes:\n  - openid\n  - email\n  - profile\n  - offline_access\n  protected_resource_metadata: https://mcp.tamarind.bio/.well-known/oauth-protected-resource\n  sources:\n  - https://docs.tamarind.bio/tamarind/mcp-server.md\n  - https://mcp.tamarind.bio/.well-known/oauth-protected-resource\ndocs: https://docs.tamarind.bio/tamarind/mcp-server.md\n\
  notes:\n- 'The MCP server also accepts the x-api-key header (docs: Claude Desktop via mcp-remote, Codex env_http_headers).'\n- 'Agents without an account can obtain a trial API key: docs describe POST https://app.tamarind.bio/api/agent/provision with an empty body (not called by us); an unclaimed key expires after 30 days unless claimed (auth.md).'\n- 'Keys are per deployment: dedicated deployments have their own hosts and keys (SKILL.md).'\n- Service accounts with rollable keys are exposed in the API (createServiceAccount, rollServiceAccountKey).\n"
source_yaml_url: https://artifacts.apis.io/tamarind-bio/authentication/tamarind-bio-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Computational Biology
- Protein Design
- Structure Prediction
- Drug Discovery
- Bioinformatics
- Machine Learning
- MCP
---
