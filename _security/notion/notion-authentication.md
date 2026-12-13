---
anonymous_access: false
api_key_in: []
api_specs:
- filename: notion-blocks-api-openapi.yml
  format: yaml
  label: Notion Blocks API
  slug: notion-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-blocks-api-openapi.yml
- filename: notion-comments-api-openapi.yml
  format: yaml
  label: Notion Comments API
  slug: notion-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-comments-api-openapi.yml
- filename: notion-databases-api-openapi.yml
  format: yaml
  label: Notion Databases API
  slug: notion-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-databases-api-openapi.yml
- filename: notion-pages-api-openapi.yml
  format: yaml
  label: Notion Pages API
  slug: notion-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-pages-api-openapi.yml
- filename: notion-search-api-openapi.yml
  format: yaml
  label: Notion Search API
  slug: notion-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-search-api-openapi.yml
- filename: notion-users-api-openapi.yml
  format: yaml
  label: Notion Users API
  slug: notion-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-users-api-openapi.yml
- filename: notion-agent-skills-api-openapi.yml
  format: yaml
  label: Notion Agent Skills API
  slug: notion-agent-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-agent-skills-api-openapi.yml
- filename: notion-agents-api-openapi.yml
  format: yaml
  label: Notion Agents API
  slug: notion-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-agents-api-openapi.yml
- filename: notion-async-tasks-api-openapi.yml
  format: yaml
  label: Notion Async tasks API
  slug: notion-async-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-async-tasks-api-openapi.yml
- filename: notion-comment-webhooks-api-openapi.yml
  format: yaml
  label: Notion Comment webhooks API
  slug: notion-comment-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-comment-webhooks-api-openapi.yml
- filename: notion-custom-block-definitions-api-openapi.yml
  format: yaml
  label: Notion Custom block definitions API
  slug: notion-custom-block-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-custom-block-definitions-api-openapi.yml
- filename: notion-custom-emojis-api-openapi.yml
  format: yaml
  label: Notion Custom emojis API
  slug: notion-custom-emojis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-custom-emojis-api-openapi.yml
- filename: notion-data-source-webhooks-api-openapi.yml
  format: yaml
  label: Notion Data source webhooks API
  slug: notion-data-source-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-data-source-webhooks-api-openapi.yml
- filename: notion-data-sources-api-openapi.yml
  format: yaml
  label: Notion Data sources API
  slug: notion-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-data-sources-api-openapi.yml
- filename: notion-database-webhooks-api-openapi.yml
  format: yaml
  label: Notion Database webhooks API
  slug: notion-database-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-database-webhooks-api-openapi.yml
- filename: notion-file-upload-webhooks-api-openapi.yml
  format: yaml
  label: Notion File upload webhooks API
  slug: notion-file-upload-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-file-upload-webhooks-api-openapi.yml
- filename: notion-file-uploads-api-openapi.yml
  format: yaml
  label: Notion File uploads API
  slug: notion-file-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-file-uploads-api-openapi.yml
- filename: notion-meeting-notes-api-openapi.yml
  format: yaml
  label: Notion Meeting notes API
  slug: notion-meeting-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-meeting-notes-api-openapi.yml
- filename: notion-oauth-api-openapi.yml
  format: yaml
  label: Notion OAuth API
  slug: notion-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-oauth-api-openapi.yml
- filename: notion-page-webhooks-api-openapi.yml
  format: yaml
  label: Notion Page webhooks API
  slug: notion-page-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-page-webhooks-api-openapi.yml
- filename: notion-sessions-api-openapi.yml
  format: yaml
  label: Notion Sessions API
  slug: notion-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-sessions-api-openapi.yml
- filename: notion-view-webhooks-api-openapi.yml
  format: yaml
  label: Notion View webhooks API
  slug: notion-view-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-view-webhooks-api-openapi.yml
- filename: notion-views-api-openapi.yml
  format: yaml
  label: Notion Views API
  slug: notion-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notion/openapi/notion-views-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Notion Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Notion secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Notion
provider_slug: notion
scheme_count: 2
schemes:
- description: Notion API uses bearer token authentication. Obtain an integration token from https://www.notion.so/my-integrations. Pass the token in the Authorization header as "Bearer {token}".
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/notion-openapi.yml
  token_types:
  - internal integration token
  - personal access token
  type: http
- capabilities_docs: https://developers.notion.com/reference/capabilities
  description: Public connections authorize end users via OAuth 2.0 authorization code flow. What a token can do is governed by integration "capabilities" (read/insert/update content, read/insert comments, read user info) rather than granular OAuth scopes.
  docs: https://developers.notion.com/guides/get-started/authorization
  flows:
  - authorizationUrl: https://api.notion.com/v1/oauth/authorize
    flow: authorizationCode
    refresh: true
    tokenUrl: https://api.notion.com/v1/oauth/token
  name: oauth2
  sources:
  - https://developers.notion.com/reference/authentication
  type: oauth2
slug: notion-authentication
source_filename: notion-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-06-20'\nmethod: searched\nsource: openapi/notion-openapi.yml\ndocs: https://developers.notion.com/reference/authentication\nsummary:\n  types:\n  - http\n  - oauth2\n  api_key_in: []\n  oauth2_flows:\n  - authorizationCode\n  authorization_model: capabilities\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Notion API uses bearer token authentication. Obtain an integration token from\n    https://www.notion.so/my-integrations. Pass the token in the Authorization header as \"Bearer\n    {token}\".\n  token_types:\n  - internal integration token\n  - personal access token\n  sources:\n  - openapi/notion-openapi.yml\n- name: oauth2\n  type: oauth2\n  description: >-\n    Public connections authorize end users via OAuth 2.0 authorization code flow.\n    What a token can do is governed by integration \"capabilities\" (read/insert/update\n    content, read/insert comments, read user info) rather than granular OAuth scopes.\n  flows:\n\
  \  - flow: authorizationCode\n    authorizationUrl: https://api.notion.com/v1/oauth/authorize\n    tokenUrl: https://api.notion.com/v1/oauth/token\n    refresh: true\n  docs: https://developers.notion.com/guides/get-started/authorization\n  capabilities_docs: https://developers.notion.com/reference/capabilities\n  sources:\n  - https://developers.notion.com/reference/authentication\nnotes:\n  - The remote Notion MCP server (mcp.notion.com) requires user-based OAuth; discovery at /.well-known/oauth-authorization-server.\n  - No granular OAuth scope surface — capabilities are configured per integration; scopes/ artifact intentionally omitted.\n"
source_yaml_url: https://artifacts.apis.io/notion/authentication/notion-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Collaboration
- Database
- Ideas
- Notes
- Productivity
- Project
- T1
- Task
- Wiki
- Workspace
- Knowledge Management
---
