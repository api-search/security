---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: playnance-agents-api-openapi.yml
  format: yaml
  label: Playnance Agents API
  slug: playnance-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-agents-api-openapi.yml
- filename: playnance-ai-api-openapi.yml
  format: yaml
  label: Playnance AI API
  slug: playnance-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-ai-api-openapi.yml
- filename: playnance-app-catalog-items-api-openapi.yml
  format: yaml
  label: Playnance App Catalog Items API
  slug: playnance-app-catalog-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-app-catalog-items-api-openapi.yml
- filename: playnance-app-folders-api-openapi.yml
  format: yaml
  label: Playnance App Folders API
  slug: playnance-app-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-app-folders-api-openapi.yml
- filename: playnance-apps-api-openapi.yml
  format: yaml
  label: Playnance Apps API
  slug: playnance-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-apps-api-openapi.yml
- filename: playnance-apps-trash-api-openapi.yml
  format: yaml
  label: Playnance Apps Trash API
  slug: playnance-apps-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-apps-trash-api-openapi.yml
- filename: playnance-billing-api-openapi.yml
  format: yaml
  label: Playnance Billing API
  slug: playnance-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-billing-api-openapi.yml
- filename: playnance-external-auth-api-openapi.yml
  format: yaml
  label: Playnance External Auth API
  slug: playnance-external-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-external-auth-api-openapi.yml
- filename: playnance-files-api-openapi.yml
  format: yaml
  label: Playnance Files API
  slug: playnance-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-files-api-openapi.yml
- filename: playnance-fonts-api-openapi.yml
  format: yaml
  label: Playnance Fonts API
  slug: playnance-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-fonts-api-openapi.yml
- filename: playnance-payment-webhooks-api-openapi.yml
  format: yaml
  label: Playnance Payment Webhooks API
  slug: playnance-payment-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-payment-webhooks-api-openapi.yml
- filename: playnance-payments-api-openapi.yml
  format: yaml
  label: Playnance Payments API
  slug: playnance-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-payments-api-openapi.yml
- filename: playnance-session-recordings-api-openapi.yml
  format: yaml
  label: Playnance Session Recordings API
  slug: playnance-session-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-session-recordings-api-openapi.yml
- filename: playnance-socket-sessions-api-openapi.yml
  format: yaml
  label: Playnance Socket Sessions API
  slug: playnance-socket-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-socket-sessions-api-openapi.yml
- filename: playnance-workspace-api-openapi.yml
  format: yaml
  label: Playnance Workspace API
  slug: playnance-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-workspace-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Playnance Authentication
name_suffix: Authentication
oauth_flows: []
overview: Playnance secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Playnance
provider_slug: playnance
scheme_count: 2
schemes:
- description: 'Personal access token, sent as `Authorization: Bearer <token>`. Each operation lists the permission it needs: `read_only` or `full_access`. A full-access token can call every operation. A read-only token can call only the operations that list `read_only`; anything else returns 403 `read_only_credential_route_not_allowed`.'
  name: PersonalAccessTokenAuth
  scheme: bearer
  sources:
  - openapi/playnance-openapi.json
  type: http
- description: 'Workspace API key, sent as `api_key: <key>`. Each operation that accepts one lists what the key needs: a permission, `read_only` or `full_access`, like a personal access token, or a scope. A key without the scope gets 403 `workspace_api_key_scope_required`.'
  in: header
  name: WorkspaceApiKeyAuth
  parameter: api_key
  sources:
  - openapi/playnance-openapi.json
  type: apiKey
slug: playnance-authentication
source_filename: playnance-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/playnance-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: PersonalAccessTokenAuth\n  type: http\n  scheme: bearer\n  description: 'Personal access token, sent as `Authorization: Bearer <token>`. Each operation\n    lists the permission it needs: `read_only` or `full_access`. A full-access token can call\n    every operation. A read-only token can call only the operations that list `read_only`; anything\n    else returns 403 `read_only_credential_route_not_allowed`.'\n  sources:\n  - openapi/playnance-openapi.json\n- name: WorkspaceApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: api_key\n  description: 'Workspace API key, sent as `api_key: <key>`. Each operation that accepts one\n    lists what the key needs: a permission, `read_only` or `full_access`, like a personal access\n    token, or a scope. A key without the scope gets 403 `workspace_api_key_scope_required`.'\n\
  \  sources:\n  - openapi/playnance-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/playnance/authentication/playnance-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
---
