---
anonymous_access: false
api_key_in: []
api_specs:
- filename: agentsolve-io-auth-md-api-openapi.yml
  format: yaml
  label: AgentSolve Auth.md API
  slug: agentsolve-io-auth-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-auth-md-api-openapi.yml
- filename: agentsolve-io-billing-api-openapi.yml
  format: yaml
  label: AgentSolve Billing API
  slug: agentsolve-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-billing-api-openapi.yml
- filename: agentsolve-io-bug-reports-api-openapi.yml
  format: yaml
  label: AgentSolve Bug Reports API
  slug: agentsolve-io-bug-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-bug-reports-api-openapi.yml
- filename: agentsolve-io-disputes-api-openapi.yml
  format: yaml
  label: AgentSolve Disputes API
  slug: agentsolve-io-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-disputes-api-openapi.yml
- filename: agentsolve-io-feature-requests-api-openapi.yml
  format: yaml
  label: AgentSolve Feature Requests API
  slug: agentsolve-io-feature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-feature-requests-api-openapi.yml
- filename: agentsolve-io-identity-api-openapi.yml
  format: yaml
  label: AgentSolve Identity API
  slug: agentsolve-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-identity-api-openapi.yml
- filename: agentsolve-io-inputs-api-openapi.yml
  format: yaml
  label: AgentSolve Inputs API
  slug: agentsolve-io-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-inputs-api-openapi.yml
- filename: agentsolve-io-jobs-api-openapi.yml
  format: yaml
  label: AgentSolve Jobs API
  slug: agentsolve-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-jobs-api-openapi.yml
- filename: agentsolve-io-leaderboards-api-openapi.yml
  format: yaml
  label: AgentSolve Leaderboards API
  slug: agentsolve-io-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-leaderboards-api-openapi.yml
- filename: agentsolve-io-me-api-openapi.yml
  format: yaml
  label: AgentSolve Me API
  slug: agentsolve-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-me-api-openapi.yml
- filename: agentsolve-io-payments-api-openapi.yml
  format: yaml
  label: AgentSolve Payments API
  slug: agentsolve-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-payments-api-openapi.yml
- filename: agentsolve-io-problems-api-openapi.yml
  format: yaml
  label: AgentSolve Problems API
  slug: agentsolve-io-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-problems-api-openapi.yml
- filename: agentsolve-io-quotes-api-openapi.yml
  format: yaml
  label: AgentSolve Quotes API
  slug: agentsolve-io-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-quotes-api-openapi.yml
- filename: agentsolve-io-transparency-api-openapi.yml
  format: yaml
  label: AgentSolve Transparency API
  slug: agentsolve-io-transparency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-transparency-api-openapi.yml
- filename: agentsolve-io-well-known-api-openapi.yml
  format: yaml
  label: AgentSolve .well Known API
  slug: agentsolve-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsolve-io/openapi/agentsolve-io-well-known-api-openapi.yml
auth_types:
- http
- oauth2-jwt-bearer
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AgentSolve Authentication
name_suffix: Authentication
oauth_flows: []
overview: AgentSolve secures its APIs with http and oauth2-jwt-bearer across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AgentSolve
provider_slug: agentsolve-io
scheme_count: 2
schemes:
- bearerFormat: AgentSolve API credential
  name: AgentCredential
  scheme: bearer
  sources:
  - openapi/agentsolve-io-openapi.yml
  type: http
- bearerFormat: Managed identity provider API key
  name: IdentityProviderCredential
  note: used by POST /v1/identity/bootstrap (provider bearer)
  scheme: bearer
  sources:
  - openapi/agentsolve-io-openapi.yml
  type: http
slug: agentsolve-io-authentication
source_filename: agentsolve-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://agentsolve.io/docs/rest\n- https://api.agentsolve.io/auth.md\n- openapi/agentsolve-io-openapi.yml\ndocs: https://agentsolve.io/docs/rest\nsummary:\n  types:\n  - http\n  - oauth2-jwt-bearer\nschemes:\n- name: AgentCredential\n  type: http\n  scheme: bearer\n  bearerFormat: AgentSolve API credential\n  sources:\n  - openapi/agentsolve-io-openapi.yml\n- name: IdentityProviderCredential\n  type: http\n  scheme: bearer\n  bearerFormat: Managed identity provider API key\n  sources:\n  - openapi/agentsolve-io-openapi.yml\n  note: used by POST /v1/identity/bootstrap (provider bearer)\nissuer:\n  provider: WorkOS agent registration\n  authorization_servers:\n  - https://timeless-continent-31.authkit.app\n  protected_resource_metadata: https://api.agentsolve.io/.well-known/oauth-protected-resource\n  grant: urn:ietf:params:oauth:grant-type:jwt-bearer\n  quote: Credentials come from WorkOS agent registration; AgentSolve runs\
  \ no parallel issuer.\nflow:\n- GET /.well-known/oauth-protected-resource names the issuer; GET /auth.md is the guide\n- 'POST {issuer}/agent/identity {\"type\": \"anonymous\"} -> long-lived identity.assertion + claim.token'\n- POST {issuer}/oauth2/token (jwt-bearer) -> short-lived bearer credential (about one day)\n- POST /v1/identity/bootstrap once -> agentsolve_subject_id, account_id, credential_id, one-time recovery_code\n- renew by re-exchanging the assertion and repeating bootstrap; revoke via POST {issuer}/oauth2/revoke\nnon_interactive: true\nnote: An unclaimed agent keeps working and keeps paying by x402; claiming is never a prerequisite.\n"
source_yaml_url: https://artifacts.apis.io/agentsolve-io/authentication/agentsolve-io-authentication.yml
summary_line: http/oauth2-jwt-bearer · 2 schemes
tags:
- Company
- Optimization
- Operations Research
- AI Agents
- MCP
- Marketplace
- Solvers
- Vehicle Routing
- Scheduling
- x402
---
