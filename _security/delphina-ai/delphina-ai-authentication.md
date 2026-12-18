---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Delphina Authentication
name_suffix: Authentication
oauth_flows: []
overview: Delphina declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Delphina
provider_slug: delphina-ai
scheme_count: 5
schemes:
- admin_choice: When authorizing, admins choose Standard Tools or Standard & Administrative Tools.
  applies_to: Delphina MCP server
  description: Delphina uses OAuth for MCP authorization when your client supports it. OAuth is preferred because it is usually simpler to set up and more secure
  docs: https://docs.delphina.ai/integrations/delphina-mcp
  name: oauth2-mcp
  type: oauth2
- applies_to: Delphina MCP server
  description: An MCP token can call the Delphina MCP server and nothing else. It carries the mcp and warehouse:query scopes ... It cannot call the REST API. MCP tokens don't expire
  docs: https://docs.delphina.ai/integrations/delphina-mcp#token-authorization
  header: 'Authorization: Bearer YOUR_TOKEN'
  name: mcp-token
  scheme: bearer
  type: http
- applies_to: Delphina HTTP API and MCP server
  description: Account's long-lived API key, re-copyable at any time; has no scopes, so it can do anything the user can.
  docs: https://docs.delphina.ai/user-settings#api-key
  header: 'Authorization: Bearer YOUR_API_KEY'
  name: personal-api-key
  scheme: bearer
  type: http
- applies_to: Delphina HTTP API and MCP server
  description: Individually revocable tokens with optional expiration (No expiration, or 7 / 30 / 90 / 180 / 365 days); shown once, then masked (prefix + last four characters).
  docs: https://docs.delphina.ai/user-settings#api-tokens
  name: personal-api-token
  scheme: bearer
  type: http
- applies_to: Delphina HTTP API and MCP server
  description: Tokens held by a service account (identifier name@<org>.svc.delphina.ai), acting with its assigned workspace roles (Developer, Explorer, Viewer) and home workspace; expiration No expiration or 7 / 30 / 90 / 180 / 365 days; revocation immediate and cannot be undone.
  docs: https://docs.delphina.ai/administration/service-accounts
  name: service-account-token
  scheme: bearer
  type: http
slug: delphina-ai-authentication
source_filename: delphina-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.delphina.ai/integrations/delphina-mcp\ndocs: https://docs.delphina.ai/user-settings\nsummary: >-\n  No OpenAPI is published, so nothing was derived from a contract. The docs describe bearer-token\n  credentials for the Delphina HTTP API and the remote MCP server (https://app.delphina.ai/api/mcp),\n  plus OAuth for MCP clients that support it. Service accounts are non-human identities holding\n  workspace-scoped bearer tokens. \"API access may need to be enabled for your account.\"\nschemes:\n- name: oauth2-mcp\n  type: oauth2\n  applies_to: Delphina MCP server\n  description: \"Delphina uses OAuth for MCP authorization when your client supports it. OAuth is preferred because it is usually simpler to set up and more secure\"\n  admin_choice: When authorizing, admins choose Standard Tools or Standard & Administrative Tools.\n  docs: https://docs.delphina.ai/integrations/delphina-mcp\n- name: mcp-token\n  type: http\n\
  \  scheme: bearer\n  header: 'Authorization: Bearer YOUR_TOKEN'\n  applies_to: Delphina MCP server\n  description: \"An MCP token can call the Delphina MCP server and nothing else. It carries the mcp and warehouse:query scopes ... It cannot call the REST API. MCP tokens don't expire\"\n  docs: https://docs.delphina.ai/integrations/delphina-mcp#token-authorization\n- name: personal-api-key\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer YOUR_API_KEY'\n  applies_to: Delphina HTTP API and MCP server\n  description: Account's long-lived API key, re-copyable at any time; has no scopes, so it can do anything the user can.\n  docs: https://docs.delphina.ai/user-settings#api-key\n- name: personal-api-token\n  type: http\n  scheme: bearer\n  applies_to: Delphina HTTP API and MCP server\n  description: Individually revocable tokens with optional expiration (No expiration, or 7 / 30 / 90 / 180 / 365 days); shown once, then masked (prefix + last four characters).\n  docs: https://docs.delphina.ai/user-settings#api-tokens\n\
  - name: service-account-token\n  type: http\n  scheme: bearer\n  applies_to: Delphina HTTP API and MCP server\n  description: Tokens held by a service account (identifier name@<org>.svc.delphina.ai), acting with its assigned workspace roles (Developer, Explorer, Viewer) and home workspace; expiration No expiration or 7 / 30 / 90 / 180 / 365 days; revocation immediate and cannot be undone.\n  docs: https://docs.delphina.ai/administration/service-accounts\n"
source_yaml_url: https://artifacts.apis.io/delphina-ai/authentication/delphina-ai-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Artificial Intelligence
- Analytics
- Data Warehouse
- Business Intelligence
- MCP
- Text To SQL
---
