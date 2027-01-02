---
anonymous_access: false
api_key_in: []
api_specs:
- filename: axad-ai-account-and-billing-api-openapi.yml
  format: yaml
  label: Axad Account and billing API
  slug: axad-ai-account-and-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-account-and-billing-api-openapi.yml
- filename: axad-ai-cards-api-openapi.yml
  format: yaml
  label: Axad Cards API
  slug: axad-ai-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-cards-api-openapi.yml
- filename: axad-ai-lessons-and-materials-api-openapi.yml
  format: yaml
  label: Axad Lessons and materials API
  slug: axad-ai-lessons-and-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-lessons-and-materials-api-openapi.yml
- filename: axad-ai-library-api-openapi.yml
  format: yaml
  label: Axad Library API
  slug: axad-ai-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-library-api-openapi.yml
- filename: axad-ai-oauth-api-openapi.yml
  format: yaml
  label: Axad OAuth API
  slug: axad-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-oauth-api-openapi.yml
- filename: axad-ai-practice-api-openapi.yml
  format: yaml
  label: Axad Practice API
  slug: axad-ai-practice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-practice-api-openapi.yml
- filename: axad-ai-profile-api-openapi.yml
  format: yaml
  label: Axad Profile API
  slug: axad-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-profile-api-openapi.yml
- filename: axad-ai-runbooks-api-openapi.yml
  format: yaml
  label: Axad Runbooks API
  slug: axad-ai-runbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-runbooks-api-openapi.yml
- filename: axad-ai-speech-and-pictures-api-openapi.yml
  format: yaml
  label: Axad Speech and pictures API
  slug: axad-ai-speech-and-pictures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axad-ai/openapi/axad-ai-speech-and-pictures-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Axad Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Axad secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Axad
provider_slug: axad-ai
scheme_count: 1
schemes:
- client_authentication:
  - none (public client)
  - 'private_key_jwt (RFC 7523: RS256, RS384, RS512, PS256, ES256, ES384, EdDSA)'
  client_registration:
  - Dynamic Client Registration (RFC 7591) at https://axad.ai/v1/oauth/register
  - Client ID Metadata Document as the client_id
  description: 'OAuth 2.1, PKCE S256; public clients, or private_key_jwt for a client named by a metadata document. Metadata: https://axad.ai/.well-known/oauth-authorization-server (RFC 8414).'
  flows:
  - authorizationUrl: https://axad.ai/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://axad.ai/v1/oauth/token
  learner_sign_in: Apple, Google or an emailed code on axad.ai
  metadata:
    authorization_server: https://axad.ai/.well-known/oauth-authorization-server
    protected_resource: https://mcp.axad.ai/.well-known/oauth-protected-resource
  name: oauth2
  pkce: S256 required
  revocation_endpoint: https://axad.ai/v1/oauth/revoke
  sources:
  - openapi/axad-ai-openapi.yml
  token_lifetimes:
    access_token: 1 hour
    refresh_token: 60 days, works once
  type: oauth2
  userinfo_endpoint: https://axad.ai/v1/oauth/userinfo
slug: axad-ai-authentication
source_filename: axad-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://axad.ai/developers\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://axad.ai/oauth/authorize\n    tokenUrl: https://axad.ai/v1/oauth/token\n    scopes: 1\n  description: 'OAuth 2.1, PKCE S256; public clients, or private_key_jwt for a client named by a metadata document. Metadata: https://axad.ai/.well-known/oauth-authorization-server (RFC 8414).'\n  sources:\n  - openapi/axad-ai-openapi.yml\n  pkce: S256 required\n  client_authentication:\n  - none (public client)\n  - 'private_key_jwt (RFC 7523: RS256, RS384, RS512, PS256, ES256, ES384, EdDSA)'\n  client_registration:\n  - Dynamic Client Registration (RFC 7591) at https://axad.ai/v1/oauth/register\n  - Client ID Metadata Document as the client_id\n  token_lifetimes:\n    access_token: 1 hour\n    refresh_token: 60 days, works once\n\
  \  metadata:\n    authorization_server: https://axad.ai/.well-known/oauth-authorization-server\n    protected_resource: https://mcp.axad.ai/.well-known/oauth-protected-resource\n  revocation_endpoint: https://axad.ai/v1/oauth/revoke\n  userinfo_endpoint: https://axad.ai/v1/oauth/userinfo\n  learner_sign_in: Apple, Google or an emailed code on axad.ai\ndocs: https://axad.ai/developers\n"
source_yaml_url: https://artifacts.apis.io/axad-ai/authentication/axad-ai-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Language Learning
- Education
- AI Tutor
- MCP
- Flashcards
- Dutch
- Exam Preparation
- OAuth 2.1
---
