---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sendsetsapi-com-realtime-asyncapi.yml
  format: yaml
  label: SendSets Realtime Gateway
  slug: sendsets-realtime-gateway
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/sendsetsapi-com/asyncapi/sendsetsapi-com-realtime-asyncapi.yml
- filename: sendsetsapi-com-account-org-api-openapi.yml
  format: yaml
  label: SendSets Account Org API
  slug: sendsetsapi-com-account-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-account-org-api-openapi.yml
- filename: sendsetsapi-com-agent-policies-api-openapi.yml
  format: yaml
  label: SendSets agent policies API
  slug: sendsetsapi-com-agent-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-agent-policies-api-openapi.yml
- filename: sendsetsapi-com-agent-tools-api-openapi.yml
  format: yaml
  label: SendSets agent tools API
  slug: sendsetsapi-com-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-agent-tools-api-openapi.yml
- filename: sendsetsapi-com-analytics-api-openapi.yml
  format: yaml
  label: SendSets Analytics API
  slug: sendsetsapi-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-analytics-api-openapi.yml
- filename: sendsetsapi-com-api-keys-api-openapi.yml
  format: yaml
  label: SendSets API Keys API
  slug: sendsetsapi-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-api-keys-api-openapi.yml
- filename: sendsetsapi-com-app-connections-api-openapi.yml
  format: yaml
  label: SendSets app connections API
  slug: sendsetsapi-com-app-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-app-connections-api-openapi.yml
- filename: sendsetsapi-com-approvals-api-openapi.yml
  format: yaml
  label: SendSets Approvals API
  slug: sendsetsapi-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-approvals-api-openapi.yml
- filename: sendsetsapi-com-auth-api-openapi.yml
  format: yaml
  label: SendSets Auth API
  slug: sendsetsapi-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-auth-api-openapi.yml
- filename: sendsetsapi-com-campaigns-api-openapi.yml
  format: yaml
  label: SendSets Campaigns API
  slug: sendsetsapi-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-campaigns-api-openapi.yml
- filename: sendsetsapi-com-contacts-api-openapi.yml
  format: yaml
  label: SendSets Contacts API
  slug: sendsetsapi-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-contacts-api-openapi.yml
- filename: sendsetsapi-com-deliverability-ops-api-openapi.yml
  format: yaml
  label: SendSets Deliverability Ops API
  slug: sendsetsapi-com-deliverability-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-deliverability-ops-api-openapi.yml
- filename: sendsetsapi-com-mailboxes-api-openapi.yml
  format: yaml
  label: SendSets Mailboxes API
  slug: sendsetsapi-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-mailboxes-api-openapi.yml
- filename: sendsetsapi-com-managed-mailboxes-api-openapi.yml
  format: yaml
  label: SendSets managed mailboxes API
  slug: sendsetsapi-com-managed-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-managed-mailboxes-api-openapi.yml
- filename: sendsetsapi-com-product-events-api-openapi.yml
  format: yaml
  label: SendSets product events API
  slug: sendsetsapi-com-product-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-product-events-api-openapi.yml
- filename: sendsetsapi-com-runs-api-openapi.yml
  format: yaml
  label: SendSets Runs API
  slug: sendsetsapi-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-runs-api-openapi.yml
- filename: sendsetsapi-com-system-api-openapi.yml
  format: yaml
  label: SendSets System API
  slug: sendsetsapi-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-system-api-openapi.yml
- filename: sendsetsapi-com-unibox-api-openapi.yml
  format: yaml
  label: SendSets Unibox API
  slug: sendsetsapi-com-unibox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-unibox-api-openapi.yml
- filename: sendsetsapi-com-webhooks-api-openapi.yml
  format: yaml
  label: SendSets Webhooks API
  slug: sendsetsapi-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsetsapi-com/openapi/sendsetsapi-com-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SendSets Authentication
name_suffix: Authentication
oauth_flows: []
overview: SendSets secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SendSets
provider_slug: sendsetsapi-com
scheme_count: 2
schemes:
- description: A SendSets API key (ssk_...) sent as a Bearer token.
  key_prefix: ssk_
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/sendsetsapi-com-openapi.yml
  type: http
- description: OAuth 2.1 authorization code with PKCE (S256 only) for third-party apps; scopes are the permissions lowercased. Access tokens last 1 hour and are sent as Bearer tokens; dynamic client registration is open and per-IP rate limited.
  flows:
    authorizationCode:
      authorizationUrl: https://app.sendsetsapi.com/oauth/authorize
      refreshUrl: https://api.sendsetsapi.com/v1/oauth/token
      tokenUrl: https://api.sendsetsapi.com/v1/oauth/token
  issuer: https://api.sendsetsapi.com
  name: oauth2
  registration_endpoint: https://api.sendsetsapi.com/v1/oauth/register
  revocation_endpoint: https://api.sendsetsapi.com/v1/oauth/revoke
  sources:
  - https://docs.sendsetsapi.com/api/oauth/
  - https://api.sendsetsapi.com/.well-known/oauth-authorization-server
  type: oauth2
slug: sendsetsapi-com-authentication
source_filename: sendsetsapi-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- openapi/sendsetsapi-com-openapi.yml\n- https://docs.sendsetsapi.com/api/authentication/\n- https://docs.sendsetsapi.com/api/oauth/\n- https://api.sendsetsapi.com/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A SendSets API key (ssk_...) sent as a Bearer token.\n  sources:\n  - openapi/sendsetsapi-com-openapi.yml\n  key_prefix: ssk_\n- name: oauth2\n  type: oauth2\n  description: OAuth 2.1 authorization code with PKCE (S256 only) for third-party apps; scopes are the permissions lowercased. Access tokens last 1 hour and are sent as Bearer tokens; dynamic client registration\n    is open and per-IP rate limited.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.sendsetsapi.com/oauth/authorize\n      tokenUrl: https://api.sendsetsapi.com/v1/oauth/token\n      refreshUrl: https://api.sendsetsapi.com/v1/oauth/token\n\
  \  registration_endpoint: https://api.sendsetsapi.com/v1/oauth/register\n  revocation_endpoint: https://api.sendsetsapi.com/v1/oauth/revoke\n  issuer: https://api.sendsetsapi.com\n  sources:\n  - https://docs.sendsetsapi.com/api/oauth/\n  - https://api.sendsetsapi.com/.well-known/oauth-authorization-server\ndocs: https://docs.sendsetsapi.com/api/authentication/\n"
source_yaml_url: https://artifacts.apis.io/sendsetsapi-com/authentication/sendsetsapi-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Cold Email
- Email Outreach
- Sales Engagement
- AI Agents
- MCP
- A2A
- Email Deliverability
---
