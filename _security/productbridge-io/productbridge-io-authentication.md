---
anonymous_access: false
api_key_in: []
api_specs:
- filename: productbridge-io-openapi-generated.yml
  format: yaml
  label: ProductBridge API
  slug: productbridge-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productbridge-io/openapi/_ae-authored/productbridge-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: ProductBridge Authentication
name_suffix: Authentication
oauth_flows: []
overview: ProductBridge declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: ProductBridge
provider_slug: productbridge-io
scheme_count: 6
schemes:
- docs: https://docs.productbridge.io/api-reference/authentication
  field: api_key
  in: body
  key_prefix: pb_
  name: public_api_key
  note: OpenAPI 3.x cannot express an apiKey carried in the request body, so the generated contract models api_key as a required body property rather than a securityScheme.
  rotation: regenerate in Settings → Connect → API & Webhooks
  scope: organization; at most one active public API key per organization; grants access to all data in the organization (requires public_api scope)
  surface: REST API https://api.productbridge.io/api/external/v1/
  type: apiKey
- docs: https://docs.productbridge.io/integrations/ai-assistants/mcp-server
  format: 'Authorization: Bearer pb_...'
  name: mcp_bearer
  scheme: bearer
  surface: MCP https://mcp.productbridge.io/mcp
  type: http
- docs: https://docs.productbridge.io/integrations/ai-assistants/mcp-server
  format: https://mcp.productbridge.io/c/{secret}/mcp
  name: mcp_capability_url
  surface: MCP
  type: capability-url
- authorization_servers:
  - https://api.productbridge.io/
  docs: https://docs.productbridge.io/integrations/ai-assistants/mcp-server
  name: mcp_oauth
  protected_resource_metadata: https://mcp.productbridge.io/.well-known/oauth-protected-resource
  scopes:
  - mcp:tools
  surface: MCP
  type: oauth2
  version: OAuth 2.1
- docs: https://docs.productbridge.io/core-concepts/feedback-collection/widgets/identity-verification
  name: widget_identity_jwt
  note: JWT generated on the customer server with a Widget API Key
  surface: Feedback widget identity verification
  type: jwt
- algorithm: HMAC-SHA256 over the raw body, sha256= prefixed hex
  docs: https://docs.productbridge.io/api-reference/webhooks/signatures
  header: X-ProductBridge-Signature
  name: webhook_signature
  surface: outbound webhooks
  type: hmac
slug: productbridge-io-authentication
source_filename: productbridge-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.productbridge.io/api-reference/authentication\n- https://docs.productbridge.io/integrations/ai-assistants/mcp-server\n- https://docs.productbridge.io/core-concepts/feedback-collection/widgets/identity-verification\n- https://docs.productbridge.io/api-reference/webhooks/signatures\ndocs: https://docs.productbridge.io/api-reference/authentication\nsummary: The public REST API authenticates with one organization-scoped secret, sent as an api_key field in the JSON body of every request (no Authorization header, no query parameter). The MCP server accepts a bearer token, a capability URL or OAuth 2.1 (mcp:tools). Widgets identify end users with a server-signed JWT; webhooks are signed with HMAC-SHA256.\nschemes:\n- name: public_api_key\n  type: apiKey\n  in: body\n  field: api_key\n  surface: REST API https://api.productbridge.io/api/external/v1/\n  key_prefix: pb_\n  scope: organization; at most one active public\
  \ API key per organization; grants access to all data in the organization (requires public_api scope)\n  rotation: regenerate in Settings → Connect → API & Webhooks\n  docs: https://docs.productbridge.io/api-reference/authentication\n  note: OpenAPI 3.x cannot express an apiKey carried in the request body, so the generated contract models api_key as a required body property rather than a securityScheme.\n- name: mcp_bearer\n  type: http\n  scheme: bearer\n  surface: MCP https://mcp.productbridge.io/mcp\n  format: 'Authorization: Bearer pb_...'\n  docs: https://docs.productbridge.io/integrations/ai-assistants/mcp-server\n- name: mcp_capability_url\n  type: capability-url\n  surface: MCP\n  format: https://mcp.productbridge.io/c/{secret}/mcp\n  docs: https://docs.productbridge.io/integrations/ai-assistants/mcp-server\n- name: mcp_oauth\n  type: oauth2\n  surface: MCP\n  version: OAuth 2.1\n  scopes:\n  - mcp:tools\n  protected_resource_metadata: https://mcp.productbridge.io/.well-known/oauth-protected-resource\n\
  \  authorization_servers:\n  - https://api.productbridge.io/\n  docs: https://docs.productbridge.io/integrations/ai-assistants/mcp-server\n- name: widget_identity_jwt\n  type: jwt\n  surface: Feedback widget identity verification\n  note: JWT generated on the customer server with a Widget API Key\n  docs: https://docs.productbridge.io/core-concepts/feedback-collection/widgets/identity-verification\n- name: webhook_signature\n  type: hmac\n  surface: outbound webhooks\n  header: X-ProductBridge-Signature\n  algorithm: HMAC-SHA256 over the raw body, sha256= prefixed hex\n  docs: https://docs.productbridge.io/api-reference/webhooks/signatures\n"
source_yaml_url: https://artifacts.apis.io/productbridge-io/authentication/productbridge-io-authentication.yml
summary_line: 6 schemes
tags:
- Customer Feedback
- Product Management
- Customer Service
- Roadmaps
- Changelog
- Surveys
- Help Center
- Webhook
- MCP
- Artificial Intelligence
---
