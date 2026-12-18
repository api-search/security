---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: JustAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: JustAI declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: JustAI
provider_slug: justai
scheme_count: 5
schemes:
- applies_to:
  - Identify
  - Track
  - Profiles
  - Catalogs
  header: X-Api-Key
  in: header
  name: ApiKeyHeader
  recommended: true
  type: apiKey
- applies_to:
  - Catalogs
  header: Api-Key
  in: header
  name: ApiKeyHeaderCatalogs
  type: apiKey
- applies_to:
  - Identify
  - Track
  - Profiles
  - Catalogs
  name: Bearer
  note: 'Authorization: Bearer YOUR_API_KEY'
  scheme: bearer
  type: http
- applies_to:
  - Identify
  - Track
  - Profiles
  name: Basic
  note: Enter the key as the username. JustAI ignores the password.
  scheme: basic
  type: http
- applies_to:
  - MCP https://platform.justwords.ai/mcp
  name: MCPOAuth
  note: Sign in with your own JustAI login; the assistant registers itself with JustAI the first time it connects (no client ID or secret). Connection bound to one account and environment.
  source: https://docs.getjust.ai/reference/mcp/
  type: oauth2
slug: justai-authentication
source_filename: justai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://docs.getjust.ai/reference/api/\ndocs: https://docs.getjust.ai/reference/api/\nsummary: Data APIs (Identify, Track, Profiles) and Catalogs authenticate with a JustAI API key (prefix jai_), scoped\n  to one environment and to Full or Limited service access. The MCP server uses OAuth sign-in with automatic client\n  registration instead of an API key.\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  header: X-Api-Key\n  recommended: true\n  applies_to:\n  - Identify\n  - Track\n  - Profiles\n  - Catalogs\n- name: ApiKeyHeaderCatalogs\n  type: apiKey\n  in: header\n  header: Api-Key\n  applies_to:\n  - Catalogs\n- name: Bearer\n  type: http\n  scheme: bearer\n  note: 'Authorization: Bearer YOUR_API_KEY'\n  applies_to:\n  - Identify\n  - Track\n  - Profiles\n  - Catalogs\n- name: Basic\n  type: http\n  scheme: basic\n  note: Enter the key as the username. JustAI ignores the password.\n  applies_to:\n  - Identify\n\
  \  - Track\n  - Profiles\n- name: MCPOAuth\n  type: oauth2\n  note: Sign in with your own JustAI login; the assistant registers itself with JustAI the first time it connects\n    (no client ID or secret). Connection bound to one account and environment.\n  applies_to:\n  - MCP https://platform.justwords.ai/mcp\n  source: https://docs.getjust.ai/reference/mcp/\nkey_format:\n  prefix: jai_\n  shown: Once, in the API key created dialog\nprecedence: If X-Api-Key has a value JustAI checks only that key; otherwise it reads the Authorization header.\ndocs_related:\n- https://docs.getjust.ai/reference/credentials/\n- https://docs.getjust.ai/reference/catalogs/\n- https://docs.getjust.ai/reference/mcp/\n"
source_yaml_url: https://artifacts.apis.io/justai/authentication/justai-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Marketing Automation
- Lifecycle Marketing
- Email
- SMS
- Push Notifications
- Personalization
---
