---
anonymous_access: false
api_key_in: []
api_specs:
- filename: withhuman-ai-account-api-openapi.yml
  format: yaml
  label: withHuman Account API
  slug: withhuman-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-account-api-openapi.yml
- filename: withhuman-ai-agent-approval-protocol-api-openapi.yml
  format: yaml
  label: withHuman Agent Approval Protocol API
  slug: withhuman-ai-agent-approval-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-agent-approval-protocol-api-openapi.yml
- filename: withhuman-ai-agent-enrollment-api-openapi.yml
  format: yaml
  label: withHuman Agent enrollment API
  slug: withhuman-ai-agent-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-agent-enrollment-api-openapi.yml
- filename: withhuman-ai-agents-api-openapi.yml
  format: yaml
  label: withHuman Agents API
  slug: withhuman-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-agents-api-openapi.yml
- filename: withhuman-ai-api-keys-api-openapi.yml
  format: yaml
  label: withHuman API keys API
  slug: withhuman-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-api-keys-api-openapi.yml
- filename: withhuman-ai-approval-pipelines-api-openapi.yml
  format: yaml
  label: withHuman Approval pipelines API
  slug: withhuman-ai-approval-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-approval-pipelines-api-openapi.yml
- filename: withhuman-ai-audit-api-openapi.yml
  format: yaml
  label: withHuman Audit API
  slug: withhuman-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-audit-api-openapi.yml
- filename: withhuman-ai-escalation-paths-api-openapi.yml
  format: yaml
  label: withHuman Escalation paths API
  slug: withhuman-ai-escalation-paths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-escalation-paths-api-openapi.yml
- filename: withhuman-ai-invitations-api-openapi.yml
  format: yaml
  label: withHuman Invitations API
  slug: withhuman-ai-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-invitations-api-openapi.yml
- filename: withhuman-ai-members-api-openapi.yml
  format: yaml
  label: withHuman Members API
  slug: withhuman-ai-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-members-api-openapi.yml
- filename: withhuman-ai-review-queue-api-openapi.yml
  format: yaml
  label: withHuman Review queue API
  slug: withhuman-ai-review-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-review-queue-api-openapi.yml
- filename: withhuman-ai-teams-api-openapi.yml
  format: yaml
  label: withHuman Teams API
  slug: withhuman-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-teams-api-openapi.yml
- filename: withhuman-ai-webhook-endpoints-api-openapi.yml
  format: yaml
  label: withHuman Webhook endpoints API
  slug: withhuman-ai-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhuman-ai/openapi/withhuman-ai-webhook-endpoints-api-openapi.yml
auth_types: []
description: Authentication schemes for withHuman API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: withHuman Authentication
name_suffix: Authentication
oauth_flows: []
overview: withHuman declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: withHuman
provider_slug: withhuman-ai
scheme_count: 1
schemes:
- evidence: 'Both types use the `Authorization: Bearer` header.'
  header: Authorization
  how_to_obtain: Create an API key in the withHuman UI; the secret is shown once at creation and must be stored securely.
  location: header
  name: API Key
  type: http-bearer
slug: withhuman-ai-authentication
source_filename: withhuman-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://withhuman.ai/docs/web-app/api-keys.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://withhuman.ai/docs/web-app/api-keys.md\nsources:\n- https://withhuman.ai/docs/web-app/api-keys.md\n- https://withhuman.ai/docs/web-app/personal-api-keys.md\n- https://withhuman.ai/docs/web-app/organization-api-keys.md\n- https://withhuman.ai/docs/reference/api-keys.md\ndescription: Authentication schemes for withHuman API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Both types use the `Authorization: Bearer` header.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the withHuman UI; the secret is shown once at creation and must be stored securely.\nnote: No OAuth2 flows are documented for API key authentication.\ndocs: https://withhuman.ai/docs/web-app/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/withhuman-ai/authentication/withhuman-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Human-in-the-loop
- Approval
- Automation
---
