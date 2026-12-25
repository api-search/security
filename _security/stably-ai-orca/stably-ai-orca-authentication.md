---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Orca (Stably AI) Authentication
name_suffix: Authentication
oauth_flows: []
overview: Orca (Stably AI) declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Orca (Stably AI)
provider_slug: stably-ai-orca
scheme_count: 3
schemes:
- applies_to: orca serve / Remote Orca Servers and the mobile companion
  description: The pairing URL grants access to the Orca runtime; "Treat it like a password". Orca creates a separate, revocable token for each paired client, listed under Settings → Remote Orca Servers → Share this computer → Active links.
  name: runtime-pairing-link
  type: bearer-link
- applies_to: Bots reaching Slack, GitHub, Linear and webhooks via Orca Cloud
  description: '`orca auth login` prints a link to sign a headless server in; `orca auth status` checks it.'
  name: orca-cloud-sign-in
  type: interactive-browser
- applies_to: orca CLI on the same machine as the running app
  description: The CLI talks to the locally running Orca runtime; no credential is documented.
  name: local-runtime
  type: none
slug: stably-ai-orca-authentication
source_filename: stably-ai-orca-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://orca.dev/docs/remote-servers\n- https://orca.dev/docs/cli/reference\ndocs: https://orca.dev/docs/remote-servers\nnote: Orca has no hosted HTTP API and no OpenAPI securitySchemes. These are the documented credentials for its runtime surfaces. Agent provider logins (Claude, Codex, ...) belong to those providers and are run on the host via `orca account add`.\nschemes:\n- name: runtime-pairing-link\n  type: bearer-link\n  applies_to: orca serve / Remote Orca Servers and the mobile companion\n  description: The pairing URL grants access to the Orca runtime; \"Treat it like a password\". Orca creates a separate, revocable token for each paired client, listed under Settings → Remote Orca Servers → Share this computer → Active links.\n- name: orca-cloud-sign-in\n  type: interactive-browser\n  applies_to: Bots reaching Slack, GitHub, Linear and webhooks via Orca Cloud\n  description: \"`orca auth login` prints a link to\
  \ sign a headless server in; `orca auth status` checks it.\"\n- name: local-runtime\n  type: none\n  applies_to: orca CLI on the same machine as the running app\n  description: The CLI talks to the locally running Orca runtime; no credential is documented.\n"
source_yaml_url: https://artifacts.apis.io/stably-ai-orca/authentication/stably-ai-orca-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Coding Agents
- Developer Tools
- IDE
- Git Worktrees
- Open Source
- CLI
---
