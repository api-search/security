---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: ordan-io-agents-api-openapi.yml
  format: yaml
  label: ORDan Agents API
  slug: ordan-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-agents-api-openapi.yml
- filename: ordan-io-api-keys-api-openapi.yml
  format: yaml
  label: ORDan API keys API
  slug: ordan-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-api-keys-api-openapi.yml
- filename: ordan-io-approvals-api-openapi.yml
  format: yaml
  label: ORDan Approvals API
  slug: ordan-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-approvals-api-openapi.yml
- filename: ordan-io-auth-api-openapi.yml
  format: yaml
  label: ORDan Auth API
  slug: ordan-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-auth-api-openapi.yml
- filename: ordan-io-billing-api-openapi.yml
  format: yaml
  label: ORDan Billing API
  slug: ordan-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-billing-api-openapi.yml
- filename: ordan-io-calls-api-openapi.yml
  format: yaml
  label: ORDan Calls API
  slug: ordan-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-calls-api-openapi.yml
- filename: ordan-io-credentials-api-openapi.yml
  format: yaml
  label: ORDan Credentials API
  slug: ordan-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-credentials-api-openapi.yml
- filename: ordan-io-device-flow-api-openapi.yml
  format: yaml
  label: ORDan Device flow API
  slug: ordan-io-device-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-device-flow-api-openapi.yml
- filename: ordan-io-grants-api-openapi.yml
  format: yaml
  label: ORDan Grants API
  slug: ordan-io-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-grants-api-openapi.yml
- filename: ordan-io-lines-api-openapi.yml
  format: yaml
  label: ORDan Lines API
  slug: ordan-io-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-lines-api-openapi.yml
- filename: ordan-io-members-api-openapi.yml
  format: yaml
  label: ORDan Members API
  slug: ordan-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-members-api-openapi.yml
- filename: ordan-io-messages-api-openapi.yml
  format: yaml
  label: ORDan Messages API
  slug: ordan-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-messages-api-openapi.yml
- filename: ordan-io-messaging-registration-api-openapi.yml
  format: yaml
  label: ORDan Messaging registration API
  slug: ordan-io-messaging-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-messaging-registration-api-openapi.yml
- filename: ordan-io-organizations-api-openapi.yml
  format: yaml
  label: ORDan Organizations API
  slug: ordan-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-organizations-api-openapi.yml
- filename: ordan-io-policies-api-openapi.yml
  format: yaml
  label: ORDan Policies API
  slug: ordan-io-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-policies-api-openapi.yml
- filename: ordan-io-projects-api-openapi.yml
  format: yaml
  label: ORDan Projects API
  slug: ordan-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-projects-api-openapi.yml
- filename: ordan-io-purchases-api-openapi.yml
  format: yaml
  label: ORDan Purchases API
  slug: ordan-io-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-purchases-api-openapi.yml
- filename: ordan-io-usage-api-openapi.yml
  format: yaml
  label: ORDan Usage API
  slug: ordan-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-usage-api-openapi.yml
- filename: ordan-io-webhooks-api-openapi.yml
  format: yaml
  label: ORDan Webhooks API
  slug: ordan-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-webhooks-api-openapi.yml
auth_types:
- http
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: ORDan Authentication
name_suffix: Authentication
oauth_flows: []
overview: ORDan secures its APIs with http, apiKey, and oauth2 across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ORDan
provider_slug: ordan-io
scheme_count: 5
schemes:
- authority: Owner-minted project key scopes; constrained project
  bearerFormat: ordan_sk_live_…
  name: bearerKey
  principal: Project integration
  scheme: bearer
  sources:
  - openapi/ordan-io-openapi.yml
  - https://ordan.io/docs/authentication.md
  type: http
- authority: Active credential + grant + pinned policy + Line binding
  bearerFormat: ordan_sk_agent_…
  name: bearerAgent
  principal: Agent runtime
  scheme: bearer
  sources:
  - openapi/ordan-io-openapi.yml
  - https://ordan.io/docs/authentication.md
  type: http
- authority: Org membership/role; explicit owner approvals
  in: cookie
  name: sessionCookie
  parameter: ordan_session
  principal: Human
  sources:
  - openapi/ordan-io-openapi.yml
  type: apiKey
- flows:
    authorizationCode:
      authorizationUrl: https://app.ordan.io/oauth/authorize
      pkce: S256
      scopes:
      - ordan.read
      - ordan.calls
      - ordan.sms
      - offline_access
      tokenUrl: https://api.ordan.io/v1/oauth/token
  name: hostedConnectorOAuth
  note: Not declared in the OpenAPI; documented and served as RFC 8414 metadata.
  principal: Hosted connector (MCP)
  registration_endpoint: https://api.ordan.io/v1/oauth/register
  sources:
  - https://api.ordan.io/.well-known/oauth-authorization-server
  - https://ordan.io/docs/mcp-hosted.md
  type: oauth2
- flows:
    deviceCode:
      deviceAuthorizationUrl: https://api.ordan.io/v1/oauth/device/authorize
      tokenUrl: https://api.ordan.io/v1/oauth/token
  name: deviceFlow
  note: RFC 8628 device authorization; the owner approves at https://app.ordan.io/activate.
  principal: Agent pairing
  sources:
  - https://ordan.io/docs/integrations.md
  type: oauth2
slug: ordan-io-authentication
source_filename: ordan-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ORDan authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://ordan.io/docs/authentication.md\ndocs: https://ordan.io/docs/authentication.md\nsummary:\n  types:\n  - http\n  - apiKey\n  - oauth2\n  api_key_in:\n  - cookie\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  bearerFormat: ordan_sk_live_…\n  principal: Project integration\n  authority: Owner-minted project key scopes; constrained project\n  sources:\n  - openapi/ordan-io-openapi.yml\n  - https://ordan.io/docs/authentication.md\n- name: bearerAgent\n  type: http\n  scheme: bearer\n  bearerFormat: ordan_sk_agent_…\n  principal: Agent runtime\n  authority: Active credential + grant + pinned policy + Line binding\n  sources:\n  - openapi/ordan-io-openapi.yml\n  - https://ordan.io/docs/authentication.md\n- name: sessionCookie\n  type: apiKey\n  in: cookie\n  parameter: ordan_session\n  principal: Human\n  authority: Org membership/role; explicit owner approvals\n  sources:\n  -\
  \ openapi/ordan-io-openapi.yml\n- name: hostedConnectorOAuth\n  type: oauth2\n  principal: Hosted connector (MCP)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.ordan.io/oauth/authorize\n      tokenUrl: https://api.ordan.io/v1/oauth/token\n      pkce: S256\n      scopes:\n      - ordan.read\n      - ordan.calls\n      - ordan.sms\n      - offline_access\n  registration_endpoint: https://api.ordan.io/v1/oauth/register\n  sources:\n  - https://api.ordan.io/.well-known/oauth-authorization-server\n  - https://ordan.io/docs/mcp-hosted.md\n  note: Not declared in the OpenAPI; documented and served as RFC 8414 metadata.\n- name: deviceFlow\n  type: oauth2\n  principal: Agent pairing\n  flows:\n    deviceCode:\n      deviceAuthorizationUrl: https://api.ordan.io/v1/oauth/device/authorize\n      tokenUrl: https://api.ordan.io/v1/oauth/token\n  sources:\n  - https://ordan.io/docs/integrations.md\n  note: RFC 8628 device authorization; the owner approves at https://app.ordan.io/activate.\n\
  roles:\n- OWNER\n- ADMIN\n- DEVELOPER\n- BILLING\n- VIEWER\nguidance: Never transmit credentials in URL query parameters, prompts, or logs. API keys and agent secrets are shown once when issued.\n"
source_yaml_url: https://artifacts.apis.io/ordan-io/authentication/ordan-io-authentication.yml
summary_line: http/apiKey/oauth2 · 5 schemes
tags:
- Company
- AI Agents
- Telephony
- Voice
- SMS
- Phone Numbers
- MCP
- Communications
---
