---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bugsmash-io-comments-openapi-generated.yml
  format: yaml
  label: BugSmash comments API
  slug: comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-comments-openapi-generated.yml
- filename: bugsmash-io-folders-openapi-generated.yml
  format: yaml
  label: BugSmash folders API
  slug: folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-folders-openapi-generated.yml
- filename: bugsmash-io-projects-openapi-generated.yml
  format: yaml
  label: BugSmash projects API
  slug: projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-projects-openapi-generated.yml
- filename: bugsmash-io-versions-openapi-generated.yml
  format: yaml
  label: BugSmash versions API
  slug: versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-versions-openapi-generated.yml
- filename: bugsmash-io-webhooks-openapi-generated.yml
  format: yaml
  label: BugSmash webhooks API
  slug: webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-webhooks-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: BugSmash Authentication
name_suffix: Authentication
oauth_flows: []
overview: BugSmash declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: BugSmash
provider_slug: bugsmash-io
scheme_count: 2
schemes:
- applies_to: REST API https://api.bugsmash.io/api/v2
  description: Every request must include your API key in the X-API-Key request header. There are no session tokens, OAuth flows, or cookies.
  error:
    body:
      message: Unauthenticated.
      status: false
    status: 401
  header: X-API-Key
  in: header
  name: apiKey
  obtain: Log in at tools.bugsmash.io, open Settings from the profile menu, and copy the key from the API Key section.
  rotation: Regenerate the key from account settings if it is compromised.
  type: apiKey
- applies_to: MCP server https://api.bugsmash.io/mcp
  authorization_url: https://api.bugsmash.io/oauth/authorize
  client_auth: none (public clients)
  client_id_metadata_document_supported: true
  description: OAuth 2.1 Authorization Code flow with PKCE; no API key is needed to connect an AI client.
  dynamic_client_registration: true
  flow: authorizationCode
  metadata:
  - https://api.bugsmash.io/.well-known/oauth-protected-resource
  - https://api.bugsmash.io/.well-known/oauth-authorization-server
  name: mcpOAuth
  pkce: S256
  registration_url: https://api.bugsmash.io/oauth/register
  revocation_url: https://api.bugsmash.io/oauth/revoke
  token_url: https://api.bugsmash.io/oauth/token
  type: oauth2
slug: bugsmash-io-authentication
source_filename: bugsmash-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.bugsmash.io/authentication.md\n- https://helpcenter.bugsmash.io/articles/9580631-how-to-connect-and-use-bugsmash-mcp\n- https://api.bugsmash.io/.well-known/oauth-authorization-server\ndocs: https://docs.bugsmash.io/authentication\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to: REST API https://api.bugsmash.io/api/v2\n  description: Every request must include your API key in the X-API-Key request header. There are no session tokens, OAuth flows, or cookies.\n  obtain: Log in at tools.bugsmash.io, open Settings from the profile menu, and copy the key from the API Key section.\n  rotation: Regenerate the key from account settings if it is compromised.\n  error:\n    status: 401\n    body:\n      status: false\n      message: Unauthenticated.\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server https://api.bugsmash.io/mcp\n  flow: authorizationCode\n  pkce: S256\n\
  \  authorization_url: https://api.bugsmash.io/oauth/authorize\n  token_url: https://api.bugsmash.io/oauth/token\n  registration_url: https://api.bugsmash.io/oauth/register\n  revocation_url: https://api.bugsmash.io/oauth/revoke\n  client_auth: none (public clients)\n  dynamic_client_registration: true\n  client_id_metadata_document_supported: true\n  description: OAuth 2.1 Authorization Code flow with PKCE; no API key is needed to connect an AI client.\n  metadata:\n  - https://api.bugsmash.io/.well-known/oauth-protected-resource\n  - https://api.bugsmash.io/.well-known/oauth-authorization-server\nsummary:\n  rest: API key in X-API-Key header\n  mcp: OAuth 2.1 + PKCE, dynamic client registration (RFC 7591), RFC 8414 and RFC 9728 metadata published\n  plan_note: The pricing page lists \"API Access\" only on the Agency plan.\n"
source_yaml_url: https://artifacts.apis.io/bugsmash-io/authentication/bugsmash-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Visual Feedback
- Design Review
- Annotation
- Collaboration
- Bug Tracking
- Webhook
- MCP
- Proofing
---
