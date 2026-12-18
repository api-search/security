---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Flux Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flux declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Flux
provider_slug: flux-ai
scheme_count: 2
schemes:
- applies_to:
  - flux-ai:flux-mcp-server
  description: Flux uses OAuth when a client connects. Sign in with your Flux account in the browser window that opens.
  docs: https://docs.flux.ai/account/flux-mcp-server.md
  name: oauth
  organization_selection: For OAuth, select the organization on the consent page.
  protected_resource_metadata: https://app.flux.ai/.well-known/oauth-protected-resource/mcp
  type: oauth2
- applies_to:
  - flux-ai:flux-mcp-server
  - flux-ai:flux-graphql-api
  description: Create an API key in Settings → API Keys. Configure the client to send the key as a bearer token.
  docs:
  - https://docs.flux.ai/account/flux-mcp-server.md
  - https://api.flux.ai/docs/guides/api-keys/generate-your-own/
  format: 'Authorization: Bearer <your-api-key>'
  header: Authorization
  key_permissions: API key permissions control which projects and actions the client can access.
  name: api-key-bearer
  organization_selection: For an API key, select the organization when you create the key.
  scheme: bearer
  secret_handling: Since this is a secret value, there is no way to re-display the secret in the UI after you dismiss the dialog.
  type: http
slug: flux-ai-authentication
source_filename: flux-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.flux.ai/account/flux-mcp-server.md\ndocs: https://docs.flux.ai/account/flux-mcp-server.md\ndocs_additional:\n- https://api.flux.ai/docs/guides/api-keys/generate-your-own/\nsummary: >-\n  Flux publishes no OpenAPI or GraphQL schema file, so this profile is read from the docs. The MCP servers\n  (https://app.flux.ai/mcp and https://app.flux.ai/mcp/direct) accept OAuth (browser sign-in and an organization\n  consent page) or a Flux API key sent as a bearer token. The private-beta GraphQL API at api.flux.ai documents a\n  user-generated API key, created from the account menu (API Keys), shown once and not re-displayable.\nschemes:\n- name: oauth\n  type: oauth2\n  applies_to: [flux-ai:flux-mcp-server]\n  description: \"Flux uses OAuth when a client connects. Sign in with your Flux account in the browser window that opens.\"\n  organization_selection: \"For OAuth, select the organization on the consent page.\"\n  protected_resource_metadata:\
  \ https://app.flux.ai/.well-known/oauth-protected-resource/mcp\n  docs: https://docs.flux.ai/account/flux-mcp-server.md\n- name: api-key-bearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: \"Authorization: Bearer <your-api-key>\"\n  applies_to: [flux-ai:flux-mcp-server, flux-ai:flux-graphql-api]\n  description: \"Create an API key in Settings → API Keys. Configure the client to send the key as a bearer token.\"\n  key_permissions: \"API key permissions control which projects and actions the client can access.\"\n  organization_selection: \"For an API key, select the organization when you create the key.\"\n  secret_handling: \"Since this is a secret value, there is no way to re-display the secret in the UI after you dismiss the dialog.\"\n  docs:\n  - https://docs.flux.ai/account/flux-mcp-server.md\n  - https://api.flux.ai/docs/guides/api-keys/generate-your-own/\n"
source_yaml_url: https://artifacts.apis.io/flux-ai/authentication/flux-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Electronics Design
- PCB Design
- Hardware Engineering
- Artificial Intelligence
- CAD
- MCP
---
