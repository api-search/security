---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Saphira AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Saphira AI declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Saphira AI
provider_slug: saphira-ai
scheme_count: 3
schemes:
- description: Per-account API token shown under Settings > General > API token in the Saphira dashboard (https://prod.saphira.ai/dashboard/settings). The PyPI README says the token "will not change" and is supplied through the SAPHIRA_API_TOKEN environment variable; the first-party client (saphira 0.0.16, src/saphira/saphira.py) sends it as the Saphira-Authorization header to https://prod.saphira.ai.
  env_var: SAPHIRA_API_TOKEN
  evidence: https://pypi.org/project/saphira/
  header: Saphira-Authorization
  in: header
  name: SaphiraApiToken
  type: apiKey
- description: prod.saphira.ai redirects unauthenticated browsers to an Auth0 tenant (authorization code + PKCE, scope openid profile email). Interactive sign-in only; not an API credential.
  evidence: https://prod.saphira.ai/
  name: Saphira app sign-in
  type: openIdConnect
- description: docs.saphira.ai/mcp is protected by an OAuth 2.0 authorization server at https://docs.saphira.ai/mcp/oauth (scope mcp:search, dynamic client registration advertised).
  evidence: https://docs.saphira.ai/.well-known/oauth-authorization-server
  name: Docs MCP OAuth
  type: oauth2
slug: saphira-ai-authentication
source_filename: saphira-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://pypi.org/project/saphira/\n- https://www.saphira.ai/security-compliance\nschemes:\n- name: SaphiraApiToken\n  type: apiKey\n  in: header\n  header: Saphira-Authorization\n  description: Per-account API token shown under Settings > General > API token in the Saphira dashboard (https://prod.saphira.ai/dashboard/settings). The PyPI README says the token \"will not change\" and is supplied through the SAPHIRA_API_TOKEN environment variable; the first-party client (saphira 0.0.16, src/saphira/saphira.py) sends it as the Saphira-Authorization header to https://prod.saphira.ai.\n  env_var: SAPHIRA_API_TOKEN\n  evidence: https://pypi.org/project/saphira/\n- name: Saphira app sign-in\n  type: openIdConnect\n  description: prod.saphira.ai redirects unauthenticated browsers to an Auth0 tenant (authorization code + PKCE, scope openid profile email). Interactive sign-in only; not an API credential.\n  evidence: https://prod.saphira.ai/\n\
  - name: Docs MCP OAuth\n  type: oauth2\n  description: docs.saphira.ai/mcp is protected by an OAuth 2.0 authorization server at https://docs.saphira.ai/mcp/oauth (scope mcp:search, dynamic client registration advertised).\n  evidence: https://docs.saphira.ai/.well-known/oauth-authorization-server\nsummary: The security overview states API tokens are \"Scoped to specific actions (e.g., read-only on Jira extracts, write-only to gated sinks)\" and RBAC roles Admin, Auditor, Read-Only, Integrator. The developer documentation itself (docs.saphira.ai) is behind a login.\ndocs: https://pypi.org/project/saphira/\n"
source_yaml_url: https://artifacts.apis.io/saphira-ai/authentication/saphira-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Robotics
- Safety Engineering
- Requirements Management
- Validation
- Systems Engineering
---
