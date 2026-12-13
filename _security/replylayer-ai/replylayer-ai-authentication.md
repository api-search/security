---
anonymous_access: false
api_key_in: []
api_specs:
- filename: replylayer-ai-account-api-openapi.yml
  format: yaml
  label: ReplyLayer Account API
  slug: replylayer-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-account-api-openapi.yml
- filename: replylayer-ai-attachments-api-openapi.yml
  format: yaml
  label: ReplyLayer Attachments API
  slug: replylayer-ai-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-attachments-api-openapi.yml
- filename: replylayer-ai-domains-api-openapi.yml
  format: yaml
  label: ReplyLayer Domains API
  slug: replylayer-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-domains-api-openapi.yml
- filename: replylayer-ai-drafts-api-openapi.yml
  format: yaml
  label: ReplyLayer Drafts API
  slug: replylayer-ai-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-drafts-api-openapi.yml
- filename: replylayer-ai-inbound-firewall-api-openapi.yml
  format: yaml
  label: ReplyLayer Inbound Firewall API
  slug: replylayer-ai-inbound-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-inbound-firewall-api-openapi.yml
- filename: replylayer-ai-legal-holds-api-openapi.yml
  format: yaml
  label: ReplyLayer Legal Holds API
  slug: replylayer-ai-legal-holds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-legal-holds-api-openapi.yml
- filename: replylayer-ai-mailboxes-api-openapi.yml
  format: yaml
  label: ReplyLayer Mailboxes API
  slug: replylayer-ai-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-mailboxes-api-openapi.yml
- filename: replylayer-ai-messages-api-openapi.yml
  format: yaml
  label: ReplyLayer Messages API
  slug: replylayer-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-messages-api-openapi.yml
- filename: replylayer-ai-policy-api-openapi.yml
  format: yaml
  label: ReplyLayer Policy API
  slug: replylayer-ai-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-policy-api-openapi.yml
- filename: replylayer-ai-recipient-allowlist-api-openapi.yml
  format: yaml
  label: ReplyLayer Recipient Allowlist API
  slug: replylayer-ai-recipient-allowlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-recipient-allowlist-api-openapi.yml
- filename: replylayer-ai-recipients-api-openapi.yml
  format: yaml
  label: ReplyLayer Recipients API
  slug: replylayer-ai-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-recipients-api-openapi.yml
- filename: replylayer-ai-simulator-api-openapi.yml
  format: yaml
  label: ReplyLayer Simulator API
  slug: replylayer-ai-simulator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-simulator-api-openapi.yml
- filename: replylayer-ai-suppressions-api-openapi.yml
  format: yaml
  label: ReplyLayer Suppressions API
  slug: replylayer-ai-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-suppressions-api-openapi.yml
- filename: replylayer-ai-threads-api-openapi.yml
  format: yaml
  label: ReplyLayer Threads API
  slug: replylayer-ai-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-threads-api-openapi.yml
- filename: replylayer-ai-webhooks-api-openapi.yml
  format: yaml
  label: ReplyLayer Webhooks API
  slug: replylayer-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for ReplyLayer API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ReplyLayer Authentication
name_suffix: Authentication
oauth_flows: []
overview: ReplyLayer declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ReplyLayer
provider_slug: replylayer-ai
scheme_count: 2
schemes:
- evidence: 'API key — Authorization: Bearer <api_key> . This is what agents, the CLI, and any programmatic integration use.'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: Session cookie — the rl_session HTTP-only cookie the dashboard sets when a human signs in at app.replylayer.ai .
  location: cookie
  name: rl_session
  type: other
slug: replylayer-ai-authentication
source_filename: replylayer-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://replylayer.ai/docs/authentication
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://replylayer.ai/docs/authentication\nsources:\n- https://replylayer.ai/docs/authentication\n- https://replylayer.ai/agents/auth\n- https://replylayer.ai/docs/authentication.md\n- https://replylayer.ai/docs/quickstart\ndescription: Authentication schemes for ReplyLayer API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'API key — Authorization: Bearer <api_key> . This is what agents, the CLI, and any programmatic integration use.'\n  location: header\n  header: Authorization\n- type: other\n  name: rl_session\n  evidence: Session cookie — the rl_session HTTP-only cookie the dashboard sets when a human signs in at app.replylayer.ai .\n  location: cookie\ndocs: https://replylayer.ai/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/replylayer-ai/authentication/replylayer-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Email
- Security
- Automation
- Software-as-a-Service
- Communications
---
