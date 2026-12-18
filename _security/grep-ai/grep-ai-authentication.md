---
anonymous_access: false
api_key_in: []
api_specs:
- filename: grep-ai-agent-to-agent-api-openapi.yml
  format: yaml
  label: Grep AI Agent To Agent API
  slug: grep-ai-agent-to-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-agent-to-agent-api-openapi.yml
- filename: grep-ai-agentrun-observations-api-openapi.yml
  format: yaml
  label: Grep AI AgentRun observations API
  slug: grep-ai-agentrun-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-agentrun-observations-api-openapi.yml
- filename: grep-ai-agentrun-onboarding-api-openapi.yml
  format: yaml
  label: Grep AI AgentRun onboarding API
  slug: grep-ai-agentrun-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-agentrun-onboarding-api-openapi.yml
- filename: grep-ai-agents-api-openapi.yml
  format: yaml
  label: Grep AI Agents API
  slug: grep-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-agents-api-openapi.yml
- filename: grep-ai-api-keys-api-openapi.yml
  format: yaml
  label: Grep AI API Keys API
  slug: grep-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-api-keys-api-openapi.yml
- filename: grep-ai-attachments-api-openapi.yml
  format: yaml
  label: Grep AI Attachments API
  slug: grep-ai-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-attachments-api-openapi.yml
- filename: grep-ai-batch-schedules-api-openapi.yml
  format: yaml
  label: Grep AI Batch schedules API
  slug: grep-ai-batch-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-batch-schedules-api-openapi.yml
- filename: grep-ai-batches-api-openapi.yml
  format: yaml
  label: Grep AI Batches API
  slug: grep-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-batches-api-openapi.yml
- filename: grep-ai-billing-api-openapi.yml
  format: yaml
  label: Grep AI Billing API
  slug: grep-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-billing-api-openapi.yml
- filename: grep-ai-campaigns-api-openapi.yml
  format: yaml
  label: Grep AI Campaigns API
  slug: grep-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-campaigns-api-openapi.yml
- filename: grep-ai-runs-api-openapi.yml
  format: yaml
  label: Grep AI Runs API
  slug: grep-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-runs-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Grep AI Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- clientCredentials
overview: Grep AI secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and clientCredentials flow(s).
provider_name: Grep AI
provider_slug: grep-ai
scheme_count: 2
schemes:
- bearerFormat: Grep API key
  description: 'Use a Grep API key in the Authorization header: Bearer parcha-...'
  name: GrepApiKeyBearer
  scheme: bearer
  sources:
  - openapi/grep-ai-openapi.yml
  type: http
- description: Use a Descope-issued OAuth access token minted for the Grep Public API v2 resource.
  flows:
  - authorizationUrl: https://api.descope.com/oauth2/v1/apps/authorize
    flow: authorizationCode
    scopes: 5
    tokenUrl: https://api.descope.com/oauth2/v1/apps/token
  - flow: clientCredentials
    scopes: 5
    tokenUrl: https://api.descope.com/oauth2/v1/apps/token
  name: GrepOAuth2
  sources:
  - openapi/grep-ai-openapi.yml
  type: oauth2
slug: grep-ai-authentication
source_filename: grep-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://grep.ai/developers/api/auth\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  - clientCredentials\nschemes:\n- name: GrepApiKeyBearer\n  type: http\n  scheme: bearer\n  bearerFormat: Grep API key\n  description: 'Use a Grep API key in the Authorization header: Bearer parcha-...'\n  sources:\n  - openapi/grep-ai-openapi.yml\n- name: GrepOAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.descope.com/oauth2/v1/apps/authorize\n    tokenUrl: https://api.descope.com/oauth2/v1/apps/token\n    scopes: 5\n  - flow: clientCredentials\n    tokenUrl: https://api.descope.com/oauth2/v1/apps/token\n    scopes: 5\n  description: Use a Descope-issued OAuth access token minted for the Grep Public API v2 resource.\n  sources:\n  - openapi/grep-ai-openapi.yml\ndocs: https://grep.ai/developers/api/auth\nkey_format: parcha-xyz-{32_hex}\nkey_issuance: Generate\
  \ an API key from /developers/keys. Keys follow the format parcha-xyz-{32_hex} and\n  are tied to your tenant. Treat them like passwords.\nheader: 'Authorization: Bearer <key or OAuth access token>'\noauth_note: Agent and delegated integrations can use Descope-issued OAuth access tokens minted for the\n  Grep Public API v2 resource. API keys are still supported for direct server-to-server integrations.\nprotected_resource_metadata: https://api.grep.ai/.well-known/oauth-protected-resource/api/v2\ncapability_mode: When a job is shared publicly, the job_id itself acts as a read capability. No Authorization\n  header is needed for GET /api/v2/research/{public_job_id}. Capability mode is read-only. POST/PATCH/DELETE\n  always require an API key.\nfailure_statuses:\n- status: 401\n  code: unauthenticated\n  meaning: Your key is missing, malformed, or revoked. Don't retry without fixing the credential.\n- status: 403\n  code: forbidden\n  meaning: Your key is valid but lacks permission for this\
  \ resource. Often a tenant-mismatch — the job\n    belongs to another tenant.\nagent_sign_in: https://grep.ai/developers/api/agentid\n"
source_yaml_url: https://artifacts.apis.io/grep-ai/authentication/grep-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Automation
- Compliance
- Due Diligence
- MCP
- Y Combinator
---
