---
anonymous_access: false
api_key_in: []
api_specs:
- filename: filestage-io-comments-api-openapi.yml
  format: yaml
  label: Filestage Comments API
  slug: filestage-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-comments-api-openapi.yml
- filename: filestage-io-files-api-openapi.yml
  format: yaml
  label: Filestage Files API
  slug: filestage-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-files-api-openapi.yml
- filename: filestage-io-folders-api-openapi.yml
  format: yaml
  label: Filestage Folders API
  slug: filestage-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-folders-api-openapi.yml
- filename: filestage-io-project-templates-api-openapi.yml
  format: yaml
  label: Filestage Project templates API
  slug: filestage-io-project-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-project-templates-api-openapi.yml
- filename: filestage-io-projects-api-openapi.yml
  format: yaml
  label: Filestage Projects API
  slug: filestage-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-projects-api-openapi.yml
- filename: filestage-io-reviewer-groups-api-openapi.yml
  format: yaml
  label: Filestage Reviewer groups API
  slug: filestage-io-reviewer-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-reviewer-groups-api-openapi.yml
- filename: filestage-io-reviews-api-openapi.yml
  format: yaml
  label: Filestage Reviews API
  slug: filestage-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-reviews-api-openapi.yml
- filename: filestage-io-sections-api-openapi.yml
  format: yaml
  label: Filestage Sections API
  slug: filestage-io-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-sections-api-openapi.yml
- filename: filestage-io-team-members-api-openapi.yml
  format: yaml
  label: Filestage Team members API
  slug: filestage-io-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-team-members-api-openapi.yml
- filename: filestage-io-webhooks-api-openapi.yml
  format: yaml
  label: Filestage Webhooks API
  slug: filestage-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Filestage Authentication
name_suffix: Authentication
oauth_flows: []
overview: Filestage secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Filestage
provider_slug: filestage-io
scheme_count: 2
schemes:
- applies_to: REST API https://api.filestage.io/ext/v2
  header: 'Authorization: Bearer <API Key>'
  key_provisioning: 'Self-serve: Team settings > API tab > Generate API key; each team member can hold multiple keys; the key is shown once; regenerating invalidates the previous key. Business and Enterprise plans only.'
  name: bearerAuth
  rfc: RFC 6750
  scheme: bearer
  sources:
  - openapi/filestage-io-openapi.yml
  type: http
- applies_to: MCP connector https://api.filestage.io/integrations/mcp
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://app.filestage.io/integrations/oauth/authorize?source=mcp
      scopes:
        full_access: advertised in scopes_supported
      tokenUrl: https://api.filestage.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  pkce: S256
  sources:
  - https://api.filestage.io/.well-known/oauth-authorization-server
  - https://api.filestage.io/.well-known/oauth-protected-resource/integrations/mcp
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: filestage-io-authentication
source_filename: filestage-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://developers.filestage.io/docs/api/u6uhmzygi8ihj-authentication\n- https://help.filestage.io/en/articles/6619493-self-serve-api-key-access\n- https://api.filestage.io/.well-known/oauth-authorization-server\n- openapi/filestage-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/filestage-io-openapi.yml\n  applies_to: REST API https://api.filestage.io/ext/v2\n  header: 'Authorization: Bearer <API Key>'\n  rfc: RFC 6750\n  key_provisioning: 'Self-serve: Team settings > API tab > Generate API key; each team member can hold multiple keys; the key is shown once; regenerating invalidates the previous key. Business and Enterprise plans only.'\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP connector https://api.filestage.io/integrations/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.filestage.io/integrations/oauth/authorize?source=mcp\n\
  \      tokenUrl: https://api.filestage.io/oauth/token\n      scopes:\n        full_access: advertised in scopes_supported\n  pkce: S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  sources:\n  - https://api.filestage.io/.well-known/oauth-authorization-server\n  - https://api.filestage.io/.well-known/oauth-protected-resource/integrations/mcp\ndocs: https://developers.filestage.io/docs/api/u6uhmzygi8ihj-authentication\n"
source_yaml_url: https://artifacts.apis.io/filestage-io/authentication/filestage-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Online Proofing
- Review And Approval
- Creative Collaboration
- Content Governance
- Marketing Compliance
- Workflow Automation
- MCP
- Webhook
---
