---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: impulsemail-io-credentials-team-api-openapi.yml
  format: yaml
  label: ImpulseMail Credentials & Team API
  slug: impulsemail-io-credentials-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-credentials-team-api-openapi.yml
- filename: impulsemail-io-deliverability-api-openapi.yml
  format: yaml
  label: ImpulseMail Deliverability API
  slug: impulsemail-io-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-deliverability-api-openapi.yml
- filename: impulsemail-io-deliverability-dmarc-api-openapi.yml
  format: yaml
  label: ImpulseMail Deliverability & DMARC API
  slug: impulsemail-io-deliverability-dmarc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-deliverability-dmarc-api-openapi.yml
- filename: impulsemail-io-domains-api-openapi.yml
  format: yaml
  label: ImpulseMail Domains API
  slug: impulsemail-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-domains-api-openapi.yml
- filename: impulsemail-io-events-suppressions-api-openapi.yml
  format: yaml
  label: ImpulseMail Events & Suppressions API
  slug: impulsemail-io-events-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-events-suppressions-api-openapi.yml
- filename: impulsemail-io-inbound-api-openapi.yml
  format: yaml
  label: ImpulseMail Inbound API
  slug: impulsemail-io-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-inbound-api-openapi.yml
- filename: impulsemail-io-messages-scheduling-api-openapi.yml
  format: yaml
  label: ImpulseMail Messages & Scheduling API
  slug: impulsemail-io-messages-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-messages-scheduling-api-openapi.yml
- filename: impulsemail-io-reports-testing-api-openapi.yml
  format: yaml
  label: ImpulseMail Reports & Testing API
  slug: impulsemail-io-reports-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-reports-testing-api-openapi.yml
- filename: impulsemail-io-send-api-openapi.yml
  format: yaml
  label: ImpulseMail Send API
  slug: impulsemail-io-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-send-api-openapi.yml
- filename: impulsemail-io-templates-api-openapi.yml
  format: yaml
  label: ImpulseMail Templates API
  slug: impulsemail-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-templates-api-openapi.yml
- filename: impulsemail-io-webhooks-api-openapi.yml
  format: yaml
  label: ImpulseMail Webhooks API
  slug: impulsemail-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ImpulseMail Authentication
name_suffix: Authentication
oauth_flows: []
overview: ImpulseMail secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ImpulseMail
provider_slug: impulsemail-io
scheme_count: 2
schemes:
- description: Scoped ImpulseMail API key (imk_...) from app.impulsemail.io -> SMTP & API Keys.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/impulsemail-io-openapi.yml
  type: http
- description: 'Alternative API key header (imk_...) accepted anywhere Authorization: Bearer is accepted.'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/impulsemail-io-openapi.yml
  type: apiKey
slug: impulsemail-io-authentication
source_filename: impulsemail-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/impulsemail-io-openapi.yml\n- https://docs.impulsemail.io/docs/security-maintenance\n- https://docs.impulsemail.io/developers/api\n- https://mcp.impulsemail.io/.well-known/oauth-protected-resource\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Scoped ImpulseMail API key (imk_...) from app.impulsemail.io -> SMTP & API Keys.\n  sources:\n  - openapi/impulsemail-io-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Alternative API key header (imk_...) accepted anywhere Authorization: Bearer is accepted.'\n  sources:\n  - openapi/impulsemail-io-openapi.yml\ndocs: https://docs.impulsemail.io/docs/security-maintenance\nkey_scopes:\n- name: send\n  description: POST /v1/send and POST /v1/send/batch only\n- name: full\n  description: All authenticated /v1/* endpoints\nkey_controls:\n\
  - scope keys to specific verified domains\n- CIDR IP allowlist per credential (403 ip_not_allowed)\n- separate keys per environment\n- re-reveal behind 6-digit email step-up verification\n- immediate revocation\nmcp_oauth:\n  resource: https://mcp.impulsemail.io/mcp\n  authorization_server: https://mcp.impulsemail.io\n  flow: OAuth 2.1 + PKCE, RFC 7591 DCR\n  scopes_supported:\n  - mcp:tools\n  - full\n  - send\nconsole_auth:\n  provider: ImpulseID\n  url: https://auth.impulse.host/\n  note: first-party OIDC SSO, social sign-in & passkeys for the console (not the REST API)\n"
source_yaml_url: https://artifacts.apis.io/impulsemail-io/authentication/impulsemail-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Email
- Transactional Email
- SMTP
- Email Deliverability
- DMARC
- Webhook
- MCP
---
