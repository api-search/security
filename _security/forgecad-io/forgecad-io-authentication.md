---
anonymous_access: false
api_key_in: []
api_specs:
- filename: forgecad-io-capabilities-api-openapi.yml
  format: yaml
  label: ForgeCAD Capabilities API
  slug: forgecad-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgecad-io/openapi/forgecad-io-capabilities-api-openapi.yml
- filename: forgecad-io-projects-api-openapi.yml
  format: yaml
  label: ForgeCAD Projects API
  slug: forgecad-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forgecad-io/openapi/forgecad-io-projects-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ForgeCAD Authentication
name_suffix: Authentication
oauth_flows: []
overview: ForgeCAD secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ForgeCAD
provider_slug: forgecad-io
scheme_count: 2
schemes:
- description: 'Create an API token in your account, and send it as `Authorization: Bearer <token>`. Tokens retain the current user''s Project access; an output request does not grant additional access.'
  name: bearerAuth
  roles: Submitting or canceling work requires the authorized Owner or Builder role. Project viewers can inspect, quote, and download accessible outputs.
  scheme: bearer
  sources:
  - openapi/forgecad-io-openapi.yml
  - https://forgecad.io/docs-raw/hosted-outputs.md
  surface: Project Jobs HTTP API (https://forgecad.io/api/v1)
  type: http
- description: The agent must support remote MCP with OAuth. The agent opens a ForgeCAD page in the browser, the user signs in and selects Approve. MCP access requires a confirmed email address (error `email_not_confirmed` otherwise). Each sign-in is a separate connection, revocable on the Agents page of the account.
  name: mcpOAuth
  non_interactive: An agent with no browser, such as a CI job, uses an MCP token. Create one on the Agents page.
  note: Scope names are not published in the docs; the consent page "shows the agent and what it can do".
  sources:
  - https://forgecad.io/docs-raw/AI/agents.md
  surface: Remote MCP server (https://forgecad.io/mcp)
  type: oauth2
slug: forgecad-io-authentication
source_filename: forgecad-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://forgecad.io/docs-raw/hosted-outputs.md\ndocs: https://forgecad.io/docs-raw/hosted-outputs.md\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  surface: Project Jobs HTTP API (https://forgecad.io/api/v1)\n  description: 'Create an API token in your account, and send it as `Authorization: Bearer <token>`. Tokens retain the current user''s Project access; an output request does not grant additional access.'\n  roles: Submitting or canceling work requires the authorized Owner or Builder role. Project viewers can inspect, quote, and download accessible outputs.\n  sources:\n  - openapi/forgecad-io-openapi.yml\n  - https://forgecad.io/docs-raw/hosted-outputs.md\n- name: mcpOAuth\n  type: oauth2\n  surface: Remote MCP server (https://forgecad.io/mcp)\n  description: The agent must support remote MCP with OAuth. The agent opens a ForgeCAD page in the browser, the user\
  \ signs in and selects Approve. MCP access requires a confirmed email address (error `email_not_confirmed` otherwise). Each sign-in is a separate connection, revocable on the Agents page of the account.\n  non_interactive: An agent with no browser, such as a CI job, uses an MCP token. Create one on the Agents page.\n  note: Scope names are not published in the docs; the consent page \"shows the agent and what it can do\".\n  sources:\n  - https://forgecad.io/docs-raw/AI/agents.md\n"
source_yaml_url: https://artifacts.apis.io/forgecad-io/authentication/forgecad-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- CAD
- Parametric Modeling
- 3D Assets
- Robotics Simulation
- Physical AI
- MCP
- AI Agents
---
