---
anonymous_access: false
api_key_in: []
api_specs:
- filename: easycontent-io-account-and-projects-api-openapi.yml
  format: yaml
  label: EasyContent Account and projects API
  slug: easycontent-io-account-and-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-account-and-projects-api-openapi.yml
- filename: easycontent-io-briefs-api-openapi.yml
  format: yaml
  label: EasyContent Briefs API
  slug: easycontent-io-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-briefs-api-openapi.yml
- filename: easycontent-io-comments-api-openapi.yml
  format: yaml
  label: EasyContent Comments API
  slug: easycontent-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-comments-api-openapi.yml
- filename: easycontent-io-content-items-api-openapi.yml
  format: yaml
  label: EasyContent Content items API
  slug: easycontent-io-content-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-content-items-api-openapi.yml
- filename: easycontent-io-custom-structure-api-openapi.yml
  format: yaml
  label: EasyContent Custom Structure API
  slug: easycontent-io-custom-structure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-custom-structure-api-openapi.yml
- filename: easycontent-io-fields-and-suggestions-api-openapi.yml
  format: yaml
  label: EasyContent Fields and suggestions API
  slug: easycontent-io-fields-and-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-fields-and-suggestions-api-openapi.yml
- filename: easycontent-io-files-api-openapi.yml
  format: yaml
  label: EasyContent Files API
  slug: easycontent-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-files-api-openapi.yml
- filename: easycontent-io-folders-api-openapi.yml
  format: yaml
  label: EasyContent Folders API
  slug: easycontent-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-folders-api-openapi.yml
- filename: easycontent-io-history-and-activity-api-openapi.yml
  format: yaml
  label: EasyContent History and activity API
  slug: easycontent-io-history-and-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-history-and-activity-api-openapi.yml
- filename: easycontent-io-share-links-api-openapi.yml
  format: yaml
  label: EasyContent Share links API
  slug: easycontent-io-share-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-share-links-api-openapi.yml
- filename: easycontent-io-tags-and-categories-api-openapi.yml
  format: yaml
  label: EasyContent Tags and categories API
  slug: easycontent-io-tags-and-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-tags-and-categories-api-openapi.yml
- filename: easycontent-io-templates-api-openapi.yml
  format: yaml
  label: EasyContent Templates API
  slug: easycontent-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-templates-api-openapi.yml
- filename: easycontent-io-users-api-openapi.yml
  format: yaml
  label: EasyContent Users API
  slug: easycontent-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-users-api-openapi.yml
- filename: easycontent-io-versions-api-openapi.yml
  format: yaml
  label: EasyContent Versions API
  slug: easycontent-io-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-versions-api-openapi.yml
- filename: easycontent-io-workflow-and-assignments-api-openapi.yml
  format: yaml
  label: EasyContent Workflow and assignments API
  slug: easycontent-io-workflow-and-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-workflow-and-assignments-api-openapi.yml
- filename: easycontent-io-zapier-api-openapi.yml
  format: yaml
  label: EasyContent Zapier API
  slug: easycontent-io-zapier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-zapier-api-openapi.yml
- filename: easycontent-io-styleguides-api-openapi.yml
  format: yaml
  label: EasyContent Styleguides API
  slug: easycontent-io-styleguides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-styleguides-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: EasyContent Authentication
name_suffix: Authentication
oauth_flows: []
overview: EasyContent secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: EasyContent
provider_slug: easycontent-io
scheme_count: 3
schemes:
- description: 'An API key from Account → Integrations, sent as `Authorization: Bearer ec_…`. A General key can use the projects in its scope. A WordPress key can use one project. Zapier keys cannot use this API.'
  name: bearerToken
  scheme: Bearer
  sources:
  - openapi/easycontent-io-openapi.yml
  type: http
- description: 'A Zapier key from Account → Integrations, sent as `Authorization: Bearer <key>`. Only the Zapier endpoints take it.'
  name: zapierKey
  scheme: bearer
  sources:
  - openapi/easycontent-io-openapi.yml
  type: http
- description: MCP server sign-in uses OAuth 2.1 with PKCE, with client ID metadata documents or dynamic client registration, and publishes protected resource metadata (authorization server https://easycontent.io, scope easycontent). A General API key also works as a Bearer token.
  name: mcpOAuth
  sources:
  - https://easycontent.io/mcp
  - https://mcp.easycontent.io/.well-known/oauth-protected-resource/mcp
  surface: https://mcp.easycontent.io/mcp
  type: oauth2
slug: easycontent-io-authentication
source_filename: easycontent-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://easycontent.io/api/reference#tag/authentication-and-keys\n- https://easycontent.io/mcp\n- openapi/easycontent-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerToken\n  type: http\n  scheme: Bearer\n  description: 'An API key from Account → Integrations, sent as `Authorization: Bearer ec_…`. A General key can use the projects in its scope. A WordPress key can\n    use one project. Zapier keys cannot use this API.'\n  sources:\n  - openapi/easycontent-io-openapi.yml\n- name: zapierKey\n  type: http\n  scheme: bearer\n  description: 'A Zapier key from Account → Integrations, sent as `Authorization: Bearer <key>`. Only the Zapier endpoints take it.'\n  sources:\n  - openapi/easycontent-io-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  description: MCP server sign-in uses OAuth 2.1 with PKCE, with client ID metadata documents or dynamic client registration, and publishes protected resource metadata\n\
  \    (authorization server https://easycontent.io, scope easycontent). A General API key also works as a Bearer token.\n  surface: https://mcp.easycontent.io/mcp\n  sources:\n  - https://easycontent.io/mcp\n  - https://mcp.easycontent.io/.well-known/oauth-protected-resource/mcp\ndocs: https://easycontent.io/api/reference#tag/authentication-and-keys\nkey_types:\n- General (account or listed projects)\n- WordPress (one project)\n- Zapier (only /zapier endpoints)\nkey_prefix: ec_\n"
source_yaml_url: https://artifacts.apis.io/easycontent-io/authentication/easycontent-io-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- Content Management
- Content Workflow
- Approvals
- Collaboration
- Marketing
- MCP
- Webhook
---
