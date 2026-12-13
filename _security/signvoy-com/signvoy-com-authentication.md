---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: signvoy-com-agent-api-openapi.yml
  format: yaml
  label: Signvoy Agent API
  slug: signvoy-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-agent-api-openapi.yml
- filename: signvoy-com-api-keys-api-openapi.yml
  format: yaml
  label: Signvoy API Keys API
  slug: signvoy-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-api-keys-api-openapi.yml
- filename: signvoy-com-billing-api-openapi.yml
  format: yaml
  label: Signvoy Billing API
  slug: signvoy-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-billing-api-openapi.yml
- filename: signvoy-com-contacts-api-openapi.yml
  format: yaml
  label: Signvoy Contacts API
  slug: signvoy-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-contacts-api-openapi.yml
- filename: signvoy-com-documents-api-openapi.yml
  format: yaml
  label: Signvoy Documents API
  slug: signvoy-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-documents-api-openapi.yml
- filename: signvoy-com-embed-api-openapi.yml
  format: yaml
  label: Signvoy Embed API
  slug: signvoy-com-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-embed-api-openapi.yml
- filename: signvoy-com-health-api-openapi.yml
  format: yaml
  label: Signvoy Health API
  slug: signvoy-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-health-api-openapi.yml
- filename: signvoy-com-mcp-api-openapi.yml
  format: yaml
  label: Signvoy MCP API
  slug: signvoy-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-mcp-api-openapi.yml
- filename: signvoy-com-notifications-api-openapi.yml
  format: yaml
  label: Signvoy Notifications API
  slug: signvoy-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-notifications-api-openapi.yml
- filename: signvoy-com-signatures-api-openapi.yml
  format: yaml
  label: Signvoy Signatures API
  slug: signvoy-com-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-signatures-api-openapi.yml
- filename: signvoy-com-signing-api-openapi.yml
  format: yaml
  label: Signvoy Signing API
  slug: signvoy-com-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-signing-api-openapi.yml
- filename: signvoy-com-submissions-api-openapi.yml
  format: yaml
  label: Signvoy Submissions API
  slug: signvoy-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-submissions-api-openapi.yml
- filename: signvoy-com-template-gallery-api-openapi.yml
  format: yaml
  label: Signvoy Template Gallery API
  slug: signvoy-com-template-gallery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-template-gallery-api-openapi.yml
- filename: signvoy-com-template-versions-api-openapi.yml
  format: yaml
  label: Signvoy Template Versions API
  slug: signvoy-com-template-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-template-versions-api-openapi.yml
- filename: signvoy-com-templates-api-openapi.yml
  format: yaml
  label: Signvoy Templates API
  slug: signvoy-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-templates-api-openapi.yml
- filename: signvoy-com-users-api-openapi.yml
  format: yaml
  label: Signvoy Users API
  slug: signvoy-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-users-api-openapi.yml
- filename: signvoy-com-webhooks-api-openapi.yml
  format: yaml
  label: Signvoy Webhooks API
  slug: signvoy-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-webhooks-api-openapi.yml
- filename: signvoy-com-workspaces-api-openapi.yml
  format: yaml
  label: Signvoy Workspaces API
  slug: signvoy-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signvoy-com/openapi/signvoy-com-workspaces-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Signvoy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Signvoy secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Signvoy
provider_slug: signvoy-com
scheme_count: 2
schemes:
- bearerFormat: API key
  description: '**Recommended.** Signvoy API key. Create one in Workspace Settings → API Keys and pass it as `Authorization: Bearer sk_live_...`. The key implies its workspace, so `X-Workspace-Id` is optional when using an API key.'
  name: api-key
  scheme: bearer
  sources:
  - openapi/signvoy-com-openapi.json
  type: http
- description: Workspace ID for multi-tenancy. Optional when authenticating with an API key (the key already implies its workspace).
  in: header
  name: workspace-id
  parameter: X-Workspace-Id
  sources:
  - openapi/signvoy-com-openapi.json
  type: apiKey
slug: signvoy-com-authentication
source_filename: signvoy-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/signvoy-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: api-key\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: '**Recommended.** Signvoy API key. Create one in Workspace Settings → API Keys\n    and pass it as `Authorization: Bearer sk_live_...`. The key implies its workspace, so `X-Workspace-Id`\n    is optional when using an API key.'\n  sources:\n  - openapi/signvoy-com-openapi.json\n- name: workspace-id\n  type: apiKey\n  in: header\n  parameter: X-Workspace-Id\n  description: Workspace ID for multi-tenancy. Optional when authenticating with an API key\n    (the key already implies its workspace).\n  sources:\n  - openapi/signvoy-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/signvoy-com/authentication/signvoy-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- E-Signature
- Document Automation
- Software-as-a-Service
- Productivity
---
