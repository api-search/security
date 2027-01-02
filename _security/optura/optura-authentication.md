---
anonymous_access: false
api_key_in: []
api_specs:
- filename: optura-openapi-generated.yml
  format: yaml
  label: Optura Platform API
  slug: optura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optura/openapi/_ae-authored/optura-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Optura Authentication
name_suffix: Authentication
oauth_flows: []
overview: Optura declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Optura
provider_slug: optura
scheme_count: 3
schemes:
- flow: clientCredentials
  lifetime: read from expires_in in the token response
  name: oauth2ClientCredentials
  refresh_token: false
  resource: urn:optura:platform:api
  revocation: Turning API access off stops the account's API calls at once, including calls with tokens already issued.
  scopes_doc: https://docs.optura.ai/settings/service-accounts#scopes
  token_request: 'POST /api/auth/oauth2/token Authorization: Basic {base64 of client-id:client-secret} Content-Type: application/x-www-form-urlencoded grant_type=client_credentials&resource=urn:optura:platform:api&scope=use-cases.read tasks.write'
  token_url: '{platform-address}/api/auth/oauth2/token'
  token_use: Send the token as Authorization Bearer on each call to /api/v1
  type: oauth2
- description: A task's own API key, returned once when the task is created (POST /api/v1/use-cases/{id}/tasks) or issued later with POST /api/v1/tasks/{taskId}/api-keys; it keeps working at the task's execution endpoints.
  docs: https://docs.optura.ai/agents/task-creation
  name: taskApiKey
  type: apiKey
- description: SAML-based single sign-on for people signing in to the platform (not used by the Platform API).
  docs: https://docs.optura.ai/settings/sso
  name: saml-sso
  type: saml
slug: optura-authentication
source_filename: optura-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.optura.ai/settings/service-accounts\ndocs: https://docs.optura.ai/settings/service-accounts\nsummary: >-\n  The Platform API is called by service accounts using the OAuth 2.0 client-credentials grant. An Admin creates the\n  service account under Settings -> Service Accounts, turns on API access, picks a role (Audit or COE) and ticks the\n  scopes it may use. The token endpoint is on each customer's own platform address (the platform is deployed in the\n  customer's cloud account), takes HTTP Basic client credentials, and returns short-lived bearer tokens with no\n  refresh token. Separately, each task carries its own task API key, issued when the task is created, for recording\n  executions. End users sign in through SAML single sign-on.\nschemes:\n- name: oauth2ClientCredentials\n  type: oauth2\n  flow: clientCredentials\n  token_url: '{platform-address}/api/auth/oauth2/token'\n  token_request: >-\n    POST /api/auth/oauth2/token\
  \ Authorization: Basic {base64 of client-id:client-secret} Content-Type:\n    application/x-www-form-urlencoded grant_type=client_credentials&resource=urn:optura:platform:api&scope=use-cases.read tasks.write\n  resource: urn:optura:platform:api\n  token_use: Send the token as Authorization Bearer on each call to /api/v1\n  refresh_token: false\n  lifetime: read from expires_in in the token response\n  scopes_doc: https://docs.optura.ai/settings/service-accounts#scopes\n  revocation: Turning API access off stops the account's API calls at once, including calls with tokens already issued.\n- name: taskApiKey\n  type: apiKey\n  description: >-\n    A task's own API key, returned once when the task is created (POST /api/v1/use-cases/{id}/tasks) or issued later\n    with POST /api/v1/tasks/{taskId}/api-keys; it keeps working at the task's execution endpoints.\n  docs: https://docs.optura.ai/agents/task-creation\n- name: saml-sso\n  type: saml\n  description: SAML-based single sign-on for people\
  \ signing in to the platform (not used by the Platform API).\n  docs: https://docs.optura.ai/settings/sso\n"
source_yaml_url: https://artifacts.apis.io/optura/authentication/optura-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Healthcare
- Artificial Intelligence
- AI Governance
- ROI Measurement
- Enterprise Software
- Self-Hosted
---
