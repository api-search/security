---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Agiflow Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agiflow declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Agiflow
provider_slug: agiflow-io
scheme_count: 3
schemes:
- authorization_url: https://agiflow.io/api/v1/oauth/authorize
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://agiflow.io
  note: 'Recommended path: generated OAuth connection with browser authorization; the selected organization, project, work unit or task becomes the resource bound to the session. Metadata read from /.well-known/oauth-authorization-server (RFC 8414) and /.well-known/oauth-protected-resource (RFC 9728).'
  registration_endpoint: https://agiflow.io/api/v1/oauth/register
  token_url: https://agiflow.io/api/v1/oauth/token
  type: oauth2
- in: header
  name: x-api-key
  note: 'Docs: "API keys use the x-api-key header, not an OAuth Bearer token." llms-full.txt shows Authorization: Bearer {apiKey} for headless tools -- the two published sources disagree. Keys are validated by hash, expiry, enabled state, user identity and organization scope. Free plan allows 2 API keys.'
  type: apiKey
- note: agiflow-cli login uses browser device-code login and stores credentials in ~/.agiflow/credentials.json; non-interactive use reads AGIFLOW_API_KEY.
  type: deviceCode
slug: agiflow-io-authentication
source_filename: agiflow-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Agiflow authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://agiflow.io/docs/connecting-ai-tools\n- https://agiflow.io/docs/features/security\n- https://agiflow.io/.well-known/oauth-authorization-server\n- https://agiflow.io/docs/reference/cli\ndocs: https://agiflow.io/docs/connecting-ai-tools\nschemes:\n- type: oauth2\n  flow: authorizationCode\n  issuer: https://agiflow.io\n  authorization_url: https://agiflow.io/api/v1/oauth/authorize\n  token_url: https://agiflow.io/api/v1/oauth/token\n  registration_endpoint: https://agiflow.io/api/v1/oauth/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  note: 'Recommended path: generated OAuth connection with browser authorization; the selected organization, project,\n    work unit or task becomes the resource bound to the session. Metadata read from /.well-known/oauth-authorization-server\n    (RFC 8414) and /.well-known/oauth-protected-resource (RFC 9728).'\n- type: apiKey\n  in:\
  \ header\n  name: x-api-key\n  note: 'Docs: \"API keys use the x-api-key header, not an OAuth Bearer token.\" llms-full.txt shows Authorization:\n    Bearer {apiKey} for headless tools -- the two published sources disagree. Keys are validated by hash, expiry,\n    enabled state, user identity and organization scope. Free plan allows 2 API keys.'\n- type: deviceCode\n  note: agiflow-cli login uses browser device-code login and stores credentials in ~/.agiflow/credentials.json;\n    non-interactive use reads AGIFLOW_API_KEY.\n"
source_yaml_url: https://artifacts.apis.io/agiflow-io/authentication/agiflow-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Project Management
- MCP
- AI Agents
- Task Management
- Productivity
- Collaboration
---
