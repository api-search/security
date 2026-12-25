---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tuskira-analytics-api-openapi.yml
  format: yaml
  label: Tuskira Analytics API
  slug: tuskira-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-analytics-api-openapi.yml
- filename: tuskira-api-keys-api-openapi.yml
  format: yaml
  label: Tuskira API Keys API
  slug: tuskira-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-api-keys-api-openapi.yml
- filename: tuskira-auth-api-openapi.yml
  format: yaml
  label: Tuskira Auth API
  slug: tuskira-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-auth-api-openapi.yml
- filename: tuskira-cache-api-openapi.yml
  format: yaml
  label: Tuskira Cache API
  slug: tuskira-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-cache-api-openapi.yml
- filename: tuskira-connectors-api-openapi.yml
  format: yaml
  label: Tuskira Connectors API
  slug: tuskira-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-connectors-api-openapi.yml
- filename: tuskira-credential-sources-api-openapi.yml
  format: yaml
  label: Tuskira Credential Sources API
  slug: tuskira-credential-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-credential-sources-api-openapi.yml
- filename: tuskira-credentials-api-openapi.yml
  format: yaml
  label: Tuskira Credentials API
  slug: tuskira-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-credentials-api-openapi.yml
- filename: tuskira-headers-api-openapi.yml
  format: yaml
  label: Tuskira Headers API
  slug: tuskira-headers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-headers-api-openapi.yml
- filename: tuskira-ingest-api-openapi.yml
  format: yaml
  label: Tuskira Ingest API
  slug: tuskira-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-ingest-api-openapi.yml
- filename: tuskira-mcp-catalog-api-openapi.yml
  format: yaml
  label: Tuskira MCP Catalog API
  slug: tuskira-mcp-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-mcp-catalog-api-openapi.yml
- filename: tuskira-model-catalog-api-openapi.yml
  format: yaml
  label: Tuskira Model Catalog API
  slug: tuskira-model-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-model-catalog-api-openapi.yml
- filename: tuskira-models-api-openapi.yml
  format: yaml
  label: Tuskira Models API
  slug: tuskira-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-models-api-openapi.yml
- filename: tuskira-profiles-api-openapi.yml
  format: yaml
  label: Tuskira Profiles API
  slug: tuskira-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-profiles-api-openapi.yml
- filename: tuskira-service-api-openapi.yml
  format: yaml
  label: Tuskira Service API
  slug: tuskira-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-service-api-openapi.yml
- filename: tuskira-skills-api-openapi.yml
  format: yaml
  label: Tuskira Skills API
  slug: tuskira-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-skills-api-openapi.yml
- filename: tuskira-tenants-api-openapi.yml
  format: yaml
  label: Tuskira Tenants API
  slug: tuskira-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-tenants-api-openapi.yml
- filename: tuskira-users-api-openapi.yml
  format: yaml
  label: Tuskira Users API
  slug: tuskira-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuskira/openapi/tuskira-users-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tuskira Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tuskira declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tuskira
provider_slug: tuskira
scheme_count: 2
schemes:
- description: 'Gateway API key (gk_...) sent as "Authorization: Bearer gk_..." or "X-Gateway-Key: gk_...".'
  header_alternatives:
  - Authorization
  - X-Gateway-Key
  key_prefix: gk_
  name: bearerAuth
  scheme: bearer
  type: http
- description: Console session cookie set by POST /auth/login; cookie-authenticated writes must also send X-CSRF-Token.
  in: cookie
  name: cookieAuth
  parameter: gw_session
  type: apiKey
slug: tuskira-authentication
source_filename: tuskira-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/Tuskira/ai-agent-gateway/blob/main/docs/authentication.md\ndocs: https://github.com/Tuskira/ai-agent-gateway/blob/main/docs/authentication.md\nscope_note: Covers the open-source, self-hosted AI Agent Gateway control-plane API. The commercial Tuskira platform\n  (app.tuskira.ai) publishes no public API auth documentation.\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Gateway API key (gk_...) sent as \"Authorization: Bearer gk_...\" or \"X-Gateway-Key: gk_...\".'\n  header_alternatives:\n  - Authorization\n  - X-Gateway-Key\n  key_prefix: gk_\n- name: cookieAuth\n  type: apiKey\n  in: cookie\n  parameter: gw_session\n  description: Console session cookie set by POST /auth/login; cookie-authenticated writes must also send X-CSRF-Token.\nsso:\n- OIDC single sign-on for console users (auth.oidc.providers)\n- SAML 2.0 SP-initiated single sign-on for console users (auth.saml.providers,\
  \ added in 0.15.0)\nauthorization: Role/permission model; routes gated by named permissions (e.g. admin.manage, users.manage, platform.admin)\n  — see docs/security-model.md.\ntenant_override: 'A platform.admin caller may act in another tenant for one request with X-Gateway-Acting-Tenant:\n  <tenant UUID>.'\nlockout: 10 auth failures from one IP in a minute lock it out for 5 minutes (429 + Retry-After); 5 consecutive wrong\n  passwords lock an account for 15 minutes.\n"
source_yaml_url: https://artifacts.apis.io/tuskira/authentication/tuskira-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cybersecurity
- Agentic AI
- Security Operations
- Threat Exposure Management
- Vulnerability Management
- AI Agents
- MCP
---
