---
anonymous_access: false
api_key_in: []
api_specs:
- filename: oversia-ai-approvals-api-openapi.yml
  format: yaml
  label: Oversia Approvals API
  slug: oversia-ai-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-approvals-api-openapi.yml
- filename: oversia-ai-decisions-api-openapi.yml
  format: yaml
  label: Oversia Decisions API
  slug: oversia-ai-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-decisions-api-openapi.yml
- filename: oversia-ai-evidence-api-openapi.yml
  format: yaml
  label: Oversia Evidence API
  slug: oversia-ai-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-evidence-api-openapi.yml
- filename: oversia-ai-gate-api-openapi.yml
  format: yaml
  label: Oversia Gate API
  slug: oversia-ai-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-gate-api-openapi.yml
- filename: oversia-ai-reports-api-openapi.yml
  format: yaml
  label: Oversia Reports API
  slug: oversia-ai-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-reports-api-openapi.yml
- filename: oversia-ai-systems-api-openapi.yml
  format: yaml
  label: Oversia Systems API
  slug: oversia-ai-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-systems-api-openapi.yml
- filename: oversia-ai-usage-api-openapi.yml
  format: yaml
  label: Oversia Usage API
  slug: oversia-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-usage-api-openapi.yml
- filename: oversia-ai-verify-api-openapi.yml
  format: yaml
  label: Oversia Verify API
  slug: oversia-ai-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-verify-api-openapi.yml
- filename: oversia-ai-webhooks-api-openapi.yml
  format: yaml
  label: Oversia Webhooks API
  slug: oversia-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
- openIdConnect
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Oversia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Oversia secures its APIs with http, oauth2, and openIdConnect across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Oversia
provider_slug: oversia-ai
scheme_count: 3
schemes:
- description: 'API key sent as Authorization: Bearer $OVERSIA_KEY. Keys are created in the dashboard. The docs distinguish the key shown at sign-up, which "can only ask and log", from a full key; approving a held decision via POST /v1/decisions/:id/review needs a key made with "Everything, approvals too", never a connected app.'
  name: bearer
  public_operations:
  - verify
  scheme: bearer
  sources:
  - openapi/oversia-ai-openapi.yml
  - https://oversia.ai/docs
  type: http
- description: OAuth 2.1 for the account MCP server at https://oversia.ai/mcp and OAuth 2 (PKCE) sign-in for no-code tools such as the Zapier app.
  dynamic_client_registration: https://oversia.ai/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://oversia.ai/oauth/authorize
      refreshUrl: https://oversia.ai/oauth/token
      scopes:
        decisions: Account decision tools
      tokenUrl: https://oversia.ai/oauth/token
  name: oauth2
  pkce: S256
  revocation_endpoint: https://oversia.ai/oauth/revoke
  sources:
  - https://oversia.ai/.well-known/oauth-authorization-server
  - https://oversia.ai/.well-known/oauth-protected-resource
  token_endpoint_auth_methods:
  - none
  type: oauth2
- description: OpenID CIBA poll mode on business accounts. The client secret is the Oversia API key and the client_id is the AI system name; acr_values=phr insists on a passkey/biometric/device PIN. Ping and push modes are not supported.
  grant_types:
  - urn:openid:params:grant-type:ciba
  name: ciba
  openIdConnectUrl: https://oversia.ai/v1/ciba/.well-known/openid-configuration
  sources:
  - https://oversia.ai/v1/ciba/.well-known/openid-configuration
  - https://oversia.ai/docs
  token_delivery_modes:
  - poll
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  type: openIdConnect
slug: oversia-ai-authentication
source_filename: oversia-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://oversia.ai/docs\ndocs: https://oversia.ai/docs\nsummary:\n  types:\n  - http\n  - oauth2\n  - openIdConnect\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/oversia-ai-openapi.yml\n  - https://oversia.ai/docs\n  description: 'API key sent as Authorization: Bearer $OVERSIA_KEY. Keys are created in the dashboard. The docs distinguish\n    the key shown at sign-up, which \"can only ask and log\", from a full key; approving a held decision via\n    POST /v1/decisions/:id/review needs a key made with \"Everything, approvals too\", never a connected app.'\n  public_operations:\n  - verify\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://oversia.ai/oauth/authorize\n      tokenUrl: https://oversia.ai/oauth/token\n      refreshUrl: https://oversia.ai/oauth/token\n      scopes:\n        decisions: Account decision tools\n  pkce: S256\n  dynamic_client_registration:\
  \ https://oversia.ai/oauth/register\n  revocation_endpoint: https://oversia.ai/oauth/revoke\n  token_endpoint_auth_methods: [none]\n  sources:\n  - https://oversia.ai/.well-known/oauth-authorization-server\n  - https://oversia.ai/.well-known/oauth-protected-resource\n  description: OAuth 2.1 for the account MCP server at https://oversia.ai/mcp and OAuth 2 (PKCE) sign-in for no-code tools such\n    as the Zapier app.\n- name: ciba\n  type: openIdConnect\n  openIdConnectUrl: https://oversia.ai/v1/ciba/.well-known/openid-configuration\n  grant_types: ['urn:openid:params:grant-type:ciba']\n  token_delivery_modes: [poll]\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post]\n  sources:\n  - https://oversia.ai/v1/ciba/.well-known/openid-configuration\n  - https://oversia.ai/docs\n  description: OpenID CIBA poll mode on business accounts. The client secret is the Oversia API key and the client_id is the\n    AI system name; acr_values=phr insists on a passkey/biometric/device\
  \ PIN. Ping and push modes are not supported.\n"
source_yaml_url: https://artifacts.apis.io/oversia-ai/authentication/oversia-ai-authentication.yml
summary_line: http/oauth2/openIdConnect · 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Governance
- Compliance
- EU AI Act
- Human-in-the-loop
- MCP
- Agents
- Audit Trail
- Approvals
---
