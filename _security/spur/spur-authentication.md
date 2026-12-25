---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Spur Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spur declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Spur
provider_slug: spur
scheme_count: 4
schemes:
- applies_to: Spur MCP server (https://app.spurtest.com/api/mcp)
  description: Default for MCP clients. "When you connect with OAuth for the first time, your browser opens so that you can authorize access to your Spur account." The consent page lists permissions to view tests and test results, run tests on your behalf, and create and manage tests.
  flow: browser authorization initiated by the MCP client
  name: oauth
  type: oauth2
- applies_to: Spur MCP server and Spur CLI (SPUR_API_KEY)
  description: '"Your client sends the key in an `Authorization: Bearer` header." Keys start with `spur_mcp_` and work on one application only. Two key types per application: "Your application key" (acts as you) and "Bot key" (acts as the application; admins only). Keys can be regenerated or revoked under Integrations -> MCP.'
  key_prefix: spur_mcp_
  name: mcp-api-key
  scheme: bearer
  scope: per-application
  type: http
- applies_to: CI trigger webhook (POST https://app.spurtest.com/api/webhook/github)
  description: Repository API key shown in the GitHub CI/CD settings, sent in the spur-github-key header together with sha and repo headers; docs recommend storing it as the SPUR_API_KEY repository secret.
  docs: https://docs.spurtest.com/running-tests/cicd/github.md
  header: spur-github-key
  in: header
  name: spur-github-key
  type: apiKey
- applies_to: Spur CLI
  description: '`npx @spurtest/cli login` signs in with the browser; "The CLI keeps you signed in and refreshes the session on its own."'
  docs: https://docs.spurtest.com/running-tests/spur-cli.md
  name: cli-browser-session
  type: interactive
slug: spur-authentication
source_filename: spur-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.spurtest.com/analysing-tests/mcp/spur-mcp-setup.md\ndocs: https://docs.spurtest.com/analysing-tests/mcp/spur-mcp-setup.md#api-key-no-oauth\nname: Spur authentication\nschemes:\n- name: oauth\n  type: oauth2\n  applies_to: Spur MCP server (https://app.spurtest.com/api/mcp)\n  description: Default for MCP clients. \"When you connect with OAuth for the first time, your browser opens so that you can authorize access to your Spur account.\" The consent page lists permissions to view tests and test results, run tests on your behalf, and create and manage tests.\n  flow: browser authorization initiated by the MCP client\n- name: mcp-api-key\n  type: http\n  scheme: bearer\n  applies_to: Spur MCP server and Spur CLI (SPUR_API_KEY)\n  description: '\"Your client sends the key in an `Authorization: Bearer` header.\" Keys start with `spur_mcp_` and work on one application only. Two key types per application: \"Your application\
  \ key\" (acts as you) and \"Bot key\" (acts as the application; admins only). Keys can be regenerated or revoked under Integrations -> MCP.'\n  key_prefix: spur_mcp_\n  scope: per-application\n- name: spur-github-key\n  type: apiKey\n  in: header\n  header: spur-github-key\n  applies_to: CI trigger webhook (POST https://app.spurtest.com/api/webhook/github)\n  description: Repository API key shown in the GitHub CI/CD settings, sent in the spur-github-key header together with sha and repo headers; docs recommend storing it as the SPUR_API_KEY repository secret.\n  docs: https://docs.spurtest.com/running-tests/cicd/github.md\n- name: cli-browser-session\n  type: interactive\n  applies_to: Spur CLI\n  description: '`npx @spurtest/cli login` signs in with the browser; \"The CLI keeps you signed in and refreshes the session on its own.\"'\n  docs: https://docs.spurtest.com/running-tests/spur-cli.md\n"
source_yaml_url: https://artifacts.apis.io/spur/authentication/spur-authentication.yml
summary_line: 4 schemes
tags:
- Company
- QA Testing
- Test Automation
- AI Agents
- E-Commerce
- MCP
- Developer Tools
---
