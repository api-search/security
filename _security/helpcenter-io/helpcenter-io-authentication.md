---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: helpcenter-io-account-api-openapi.yml
  format: yaml
  label: HelpCenter.io Account API
  slug: helpcenter-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-account-api-openapi.yml
- filename: helpcenter-io-agent-help-centers-api-openapi.yml
  format: yaml
  label: HelpCenter.io Agent help centers API
  slug: helpcenter-io-agent-help-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-agent-help-centers-api-openapi.yml
- filename: helpcenter-io-ai-answers-api-openapi.yml
  format: yaml
  label: HelpCenter.io AI answers API
  slug: helpcenter-io-ai-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-ai-answers-api-openapi.yml
- filename: helpcenter-io-analytics-api-openapi.yml
  format: yaml
  label: HelpCenter.io Analytics API
  slug: helpcenter-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-analytics-api-openapi.yml
- filename: helpcenter-io-articles-api-openapi.yml
  format: yaml
  label: HelpCenter.io Articles API
  slug: helpcenter-io-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-articles-api-openapi.yml
- filename: helpcenter-io-categories-api-openapi.yml
  format: yaml
  label: HelpCenter.io Categories API
  slug: helpcenter-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-categories-api-openapi.yml
- filename: helpcenter-io-change-sets-api-openapi.yml
  format: yaml
  label: HelpCenter.io Change sets API
  slug: helpcenter-io-change-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-change-sets-api-openapi.yml
- filename: helpcenter-io-comments-api-openapi.yml
  format: yaml
  label: HelpCenter.io Comments API
  slug: helpcenter-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-comments-api-openapi.yml
- filename: helpcenter-io-custom-domain-api-openapi.yml
  format: yaml
  label: HelpCenter.io Custom domain API
  slug: helpcenter-io-custom-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-custom-domain-api-openapi.yml
- filename: helpcenter-io-images-api-openapi.yml
  format: yaml
  label: HelpCenter.io Images API
  slug: helpcenter-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-images-api-openapi.yml
- filename: helpcenter-io-imports-api-openapi.yml
  format: yaml
  label: HelpCenter.io Imports API
  slug: helpcenter-io-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-imports-api-openapi.yml
- filename: helpcenter-io-notes-api-openapi.yml
  format: yaml
  label: HelpCenter.io Notes API
  slug: helpcenter-io-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-notes-api-openapi.yml
- filename: helpcenter-io-redirects-api-openapi.yml
  format: yaml
  label: HelpCenter.io Redirects API
  slug: helpcenter-io-redirects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-redirects-api-openapi.yml
- filename: helpcenter-io-staged-changes-api-openapi.yml
  format: yaml
  label: HelpCenter.io Staged changes API
  slug: helpcenter-io-staged-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-staged-changes-api-openapi.yml
- filename: helpcenter-io-subfolder-hosting-api-openapi.yml
  format: yaml
  label: HelpCenter.io Subfolder hosting API
  slug: helpcenter-io-subfolder-hosting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-subfolder-hosting-api-openapi.yml
- filename: helpcenter-io-template-api-openapi.yml
  format: yaml
  label: HelpCenter.io Template API
  slug: helpcenter-io-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-template-api-openapi.yml
- filename: helpcenter-io-translations-api-openapi.yml
  format: yaml
  label: HelpCenter.io Translations API
  slug: helpcenter-io-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-translations-api-openapi.yml
- filename: helpcenter-io-webhooks-api-openapi.yml
  format: yaml
  label: HelpCenter.io Webhooks API
  slug: helpcenter-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-webhooks-api-openapi.yml
- filename: helpcenter-io-widget-and-faq-sections-api-openapi.yml
  format: yaml
  label: HelpCenter.io Widget and FAQ sections API
  slug: helpcenter-io-widget-and-faq-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helpcenter-io/openapi/helpcenter-io-widget-and-faq-sections-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: HelpCenter.io Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: HelpCenter.io secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: HelpCenter.io
provider_slug: helpcenter-io
scheme_count: 3
schemes:
- description: An API key for one help center, issued in the dashboard. Send it as `apikey`, or as `X-Api-Key` on a request with neither `apikey` nor a bearer token. Read keys hold content.read and analytics.read; write keys add content.write, webhooks.manage and embed.manage; notes.* and design.* only when the key was issued with them; domain.manage only on a write key granted "Allow managing the custom domain"
  in: header
  name: apiKey
  parameter: apikey
  sources:
  - openapi/helpcenter-io-openapi.yml
  type: apiKey
- description: 'An OAuth 2.0 access token, sent as `Authorization: Bearer <token>`. Authorization code flow with PKCE (S256 only). A token is never worth more than its person''s role on the help center it acts on.'
  flows:
  - authorizationUrl: https://helpcenter.io/oauth/authorize
    flow: authorizationCode
    scopes: 16
    tokenUrl: https://helpcenter.io/oauth/token
  name: oauth2
  sources:
  - openapi/helpcenter-io-openapi.yml
  type: oauth2
- description: 'A migration request''s `status_token`, from the `201` that filed it, sent as `Authorization: Bearer <status_token>`. It reads that one request''s status and nothing else: it is not an API key or an OAuth token, and no other credential reads the status.'
  name: migrationStatusToken
  scheme: bearer
  sources:
  - openapi/helpcenter-io-openapi.yml
  type: http
slug: helpcenter-io-authentication
source_filename: helpcenter-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.helpcenter.io/content/oauth\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: apikey\n  description: An API key for one help center, issued in the dashboard. Send it as `apikey`, or as `X-Api-Key` on\n    a request with neither `apikey` nor a bearer token. Read keys hold content.read and analytics.read; write keys\n    add content.write, webhooks.manage and embed.manage; notes.* and design.* only when the key was issued with\n    them; domain.manage only on a write key granted \"Allow managing the custom domain\"\n  sources:\n  - openapi/helpcenter-io-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://helpcenter.io/oauth/authorize\n    tokenUrl: https://helpcenter.io/oauth/token\n    scopes: 16\n  description:\
  \ 'An OAuth 2.0 access token, sent as `Authorization: Bearer <token>`. Authorization code flow with\n    PKCE (S256 only). A token is never worth more than its person''s role on the help center it acts on.'\n  sources:\n  - openapi/helpcenter-io-openapi.yml\n- name: migrationStatusToken\n  type: http\n  scheme: bearer\n  description: 'A migration request''s `status_token`, from the `201` that filed it, sent as `Authorization: Bearer\n    <status_token>`. It reads that one request''s status and nothing else: it is not an API key or an OAuth token,\n    and no other credential reads the status.'\n  sources:\n  - openapi/helpcenter-io-openapi.yml\ndocs: https://developers.helpcenter.io/content/api-keys\ndocs_pages:\n- https://developers.helpcenter.io/content/api-keys\n- https://developers.helpcenter.io/content/oauth\n- https://developers.helpcenter.io/content/scopes\n- https://developers.helpcenter.io/content/choosing-a-help-center\noauth:\n  version: OAuth 2.1\n  discovery:\n  - https://helpcenter.io/.well-known/oauth-authorization-server\n\
  \  - https://helpcenter.io/.well-known/openid-configuration\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce: S256 only\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n  - none\n  dynamic_client_registration: https://helpcenter.io/oauth/register\n  client_id_metadata_documents: true\n  access_token: RS256-signed JWT; jwks https://helpcenter.io/oauth/jwks (kid hcio-oidc-1); resource indicator sets\n    aud (https://api.helpcenter.io or https://mcp.helpcenter.io)\n  openid_connect:\n    userinfo: https://helpcenter.io/oauth/userinfo\n    id_token: RS256, valid for an hour\n  revocation: No revocation endpoint; people disconnect apps under Connected Apps in their account\napi_keys:\n  headers:\n  - apikey\n  - X-Api-Key\n  scope: one key, one help center\n  types:\n  - Read only\n  - Read & write\n  docs: https://developers.helpcenter.io/content/api-keys\nnon_interactive: true\n"
source_yaml_url: https://artifacts.apis.io/helpcenter-io/authentication/helpcenter-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Knowledge Base
- Help Center
- Customer Service
- Documentation
- Self-Service
- AI Agents
- MCP
- REST API
- Webhook
---
