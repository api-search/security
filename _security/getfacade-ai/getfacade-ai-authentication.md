---
anonymous_access: false
api_key_in: []
api_specs:
- filename: getfacade-ai-account-api-openapi.yml
  format: yaml
  label: GetFacade Account API
  slug: getfacade-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-account-api-openapi.yml
- filename: getfacade-ai-albums-api-openapi.yml
  format: yaml
  label: GetFacade Albums API
  slug: getfacade-ai-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-albums-api-openapi.yml
- filename: getfacade-ai-buildings-api-openapi.yml
  format: yaml
  label: GetFacade Buildings API
  slug: getfacade-ai-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-buildings-api-openapi.yml
- filename: getfacade-ai-designs-api-openapi.yml
  format: yaml
  label: GetFacade Designs API
  slug: getfacade-ai-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-designs-api-openapi.yml
- filename: getfacade-ai-estimates-api-openapi.yml
  format: yaml
  label: GetFacade Estimates API
  slug: getfacade-ai-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-estimates-api-openapi.yml
- filename: getfacade-ai-feedback-api-openapi.yml
  format: yaml
  label: GetFacade Feedback API
  slug: getfacade-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-feedback-api-openapi.yml
- filename: getfacade-ai-jobs-api-openapi.yml
  format: yaml
  label: GetFacade Jobs API
  slug: getfacade-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-jobs-api-openapi.yml
- filename: getfacade-ai-reference-api-openapi.yml
  format: yaml
  label: GetFacade Reference API
  slug: getfacade-ai-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-reference-api-openapi.yml
- filename: getfacade-ai-renders-api-openapi.yml
  format: yaml
  label: GetFacade Renders API
  slug: getfacade-ai-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-renders-api-openapi.yml
- filename: getfacade-ai-views-api-openapi.yml
  format: yaml
  label: GetFacade Views API
  slug: getfacade-ai-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-views-api-openapi.yml
- filename: getfacade-ai-wallet-api-openapi.yml
  format: yaml
  label: GetFacade Wallet API
  slug: getfacade-ai-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-wallet-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: GetFacade Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: GetFacade secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: GetFacade
provider_slug: getfacade-ai
scheme_count: 2
schemes:
- description: 'An agent key, issued by its owner at app.getfacade.ai → Account → Settings → API and shown

    exactly once. Every key carries a hard spend cap and can be revoked. Keys cannot issue

    keys: key management is a human action and answers 403 to an agent key.'
  name: agentKey
  scheme: bearer
  sources:
  - openapi/getfacade-ai-openapi.yaml
  type: http
- description: 'Sign-in for MCP clients connecting by URL (https://app.getfacade.ai/mcp). The person signs in

    to their GetFacade account and sets a spend cap for the connection; the access token then

    works exactly like an agent key with that cap, and appears among the account''s agent keys,

    where it can be revoked. Clients register themselves (RFC 7591) and use PKCE (S256).'
  flows:
  - authorizationUrl: https://api.getfacade.ai/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://api.getfacade.ai/oauth/token
  name: connector
  sources:
  - openapi/getfacade-ai-openapi.yaml
  type: oauth2
slug: getfacade-ai-authentication
source_filename: getfacade-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/getfacade-ai-openapi.yaml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: agentKey\n  type: http\n  scheme: bearer\n  description: |-\n    An agent key, issued by its owner at app.getfacade.ai → Account → Settings → API and shown\n    exactly once. Every key carries a hard spend cap and can be revoked. Keys cannot issue\n    keys: key management is a human action and answers 403 to an agent key.\n  sources:\n  - openapi/getfacade-ai-openapi.yaml\n- name: connector\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.getfacade.ai/oauth/authorize\n    tokenUrl: https://api.getfacade.ai/oauth/token\n    scopes: 1\n  description: |-\n    Sign-in for MCP clients connecting by URL (https://app.getfacade.ai/mcp). The person signs in\n    to their GetFacade account and sets a spend cap for the connection; the access token then\n    works\
  \ exactly like an agent key with that cap, and appears among the account's agent keys,\n    where it can be revoked. Clients register themselves (RFC 7591) and use PKCE (S256).\n  sources:\n  - openapi/getfacade-ai-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/getfacade-ai/authentication/getfacade-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Artificial Intelligence
- Architecture
- Real Estate
- Design
---
