---
anonymous_access: false
api_key_in: []
auth_types:
- password
- token
- apiKey
- openIdConnect
- other
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Actual Budget Authentication
name_suffix: Authentication
oauth_flows: []
overview: Actual Budget secures its APIs with password, token, apiKey, openIdConnect, and other across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Actual Budget
provider_slug: actualbudget-org
scheme_count: 5
schemes:
- in: init({ password })
  name: server-password
  note: This is the password you use to log into the server
  type: password
- env: ACTUAL_SESSION_TOKEN
  in: init({ sessionToken })
  name: session-token
  type: token
- in: init({ sessionToken })
  name: budget-api-key
  note: Budget-scoped API key created under Settings → General → Security → API keys; shown once; revocable; configurable permissions.
  type: apiKey
- docs: https://actualbudget.org/docs/config/oauth-auth/
  name: openid
  note: Server-side login via an OpenID provider configured in config.json (discoveryURL) or the UI; required for multiple users.
  type: openIdConnect
- in: downloadBudget(id, { password })
  name: e2e-encryption-password
  note: Decrypts end-to-end encrypted budget files; not a server credential.
  type: other
slug: actualbudget-org-authentication
source_filename: actualbudget-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource:\n- https://actualbudget.org/docs/api/\n- https://actualbudget.org/docs/api/cli/\n- https://actualbudget.org/docs/config/oauth-auth/\ndocs: https://actualbudget.org/docs/api/\nsummary: The @actual-app/api client authenticates to the user's own self-hosted sync server either with the server password or with a sessionToken; since 26.12.0 budget-scoped API keys (Settings → General → Security → API keys) can be passed as sessionToken and revoked individually. Servers can instead delegate login to an OpenID provider (required for multi-user). End-to-end encrypted budgets additionally need the encryption password.\nschemes:\n- name: server-password\n  type: password\n  in: init({ password })\n  note: This is the password you use to log into the server\n- name: session-token\n  type: token\n  in: init({ sessionToken })\n  env: ACTUAL_SESSION_TOKEN\n- name: budget-api-key\n  type: apiKey\n  in: init({ sessionToken })\n  note: Budget-scoped\
  \ API key created under Settings → General → Security → API keys; shown once; revocable; configurable permissions.\n- name: openid\n  type: openIdConnect\n  note: Server-side login via an OpenID provider configured in config.json (discoveryURL) or the UI; required for multiple users.\n  docs: https://actualbudget.org/docs/config/oauth-auth/\n- name: e2e-encryption-password\n  type: other\n  in: downloadBudget(id, { password })\n  note: Decrypts end-to-end encrypted budget files; not a server credential.\n"
source_yaml_url: https://artifacts.apis.io/actualbudget-org/authentication/actualbudget-org-authentication.yml
summary_line: password/token/apiKey/openIdConnect/other · 5 schemes
tags:
- Personal Finance
- Budgeting
- Open Source
- Local-First
- Self-Hosted
- Node.js
- CLI
---
