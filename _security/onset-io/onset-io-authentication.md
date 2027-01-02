---
anonymous_access: false
api_key_in: []
api_specs:
- filename: onset-io-contributors-api-openapi.yml
  format: yaml
  label: Onset Contributors API
  slug: onset-io-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-contributors-api-openapi.yml
- filename: onset-io-incoming-webhooks-api-openapi.yml
  format: yaml
  label: Onset Incoming Webhooks API
  slug: onset-io-incoming-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-incoming-webhooks-api-openapi.yml
- filename: onset-io-labels-api-openapi.yml
  format: yaml
  label: Onset Labels API
  slug: onset-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-labels-api-openapi.yml
- filename: onset-io-milestones-api-openapi.yml
  format: yaml
  label: Onset Milestones API
  slug: onset-io-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-milestones-api-openapi.yml
- filename: onset-io-projects-api-openapi.yml
  format: yaml
  label: Onset Projects API
  slug: onset-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-projects-api-openapi.yml
- filename: onset-io-releases-api-openapi.yml
  format: yaml
  label: Onset Releases API
  slug: onset-io-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-releases-api-openapi.yml
- filename: onset-io-subscriber-lists-api-openapi.yml
  format: yaml
  label: Onset Subscriber Lists API
  slug: onset-io-subscriber-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-subscriber-lists-api-openapi.yml
- filename: onset-io-subscribers-api-openapi.yml
  format: yaml
  label: Onset Subscribers API
  slug: onset-io-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-subscribers-api-openapi.yml
- filename: onset-io-webhooks-api-openapi.yml
  format: yaml
  label: Onset Webhooks API
  slug: onset-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-webhooks-api-openapi.yml
- filename: onset-io-workspace-api-openapi.yml
  format: yaml
  label: Onset Workspace API
  slug: onset-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-workspace-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Onset Authentication
name_suffix: Authentication
oauth_flows: []
overview: Onset declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Onset
provider_slug: onset-io
scheme_count: 4
schemes:
- applies_to: REST API
  description: Provide your API key as the basic auth username value. You do not need to provide a password.
  key_management: API keys are viewed and managed in the Onset Dashboard.
  name: basicAuth
  scheme: basic
  type: http
- applies_to: REST API
  description: 'Authorization: Bearer API_KEY (declared in the OpenAPI securitySchemes).'
  name: bearerAuth
  scheme: bearer
  type: http
- applies_to: MCP server
  description: OAuth 2.1 with PKCE (S256) and dynamic client registration; authorization server https://app.onset.io/api/auth; grant types authorization_code, client_credentials, refresh_token.
  name: mcpOAuth
  registration_endpoint: https://app.onset.io/api/auth/oauth2/register
  type: oauth2
- applies_to: Incoming webhooks
  description: The secret is baked into https://webhooks.onset.io/v1/{webhook_id}/{secret}; the URL is the credential.
  docs: https://www.onset.io/docs/developers/incoming-webhook
  name: incomingWebhookUrl
  type: url-secret
slug: onset-io-authentication
source_filename: onset-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.onset.io/docs/developers/api-reference/introduction\n- https://www.onset.io/docs/developers/mcp\n- https://app.onset.io/.well-known/oauth-authorization-server/api/auth\ndocs: https://www.onset.io/docs/developers/api-reference/introduction\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  applies_to: REST API\n  description: Provide your API key as the basic auth username value. You do not need to provide a password.\n  key_management: API keys are viewed and managed in the Onset Dashboard.\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  applies_to: REST API\n  description: 'Authorization: Bearer API_KEY (declared in the OpenAPI securitySchemes).'\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server\n  description: OAuth 2.1 with PKCE (S256) and dynamic client registration; authorization server https://app.onset.io/api/auth; grant types authorization_code, client_credentials, refresh_token.\n\
  \  registration_endpoint: https://app.onset.io/api/auth/oauth2/register\n- name: incomingWebhookUrl\n  type: url-secret\n  applies_to: Incoming webhooks\n  description: The secret is baked into https://webhooks.onset.io/v1/{webhook_id}/{secret}; the URL is the credential.\n  docs: https://www.onset.io/docs/developers/incoming-webhook\n"
source_yaml_url: https://artifacts.apis.io/onset-io/authentication/onset-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Changelog
- Release Notes
- Product Updates
- Developer Tools
- Software-as-a-Service
- MCP
- Webhook
---
