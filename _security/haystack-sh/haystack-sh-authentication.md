---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Haystack Authentication
name_suffix: Authentication
oauth_flows: []
overview: Haystack declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Haystack
provider_slug: haystack-sh
scheme_count: 1
schemes:
- description: 'Every request to https://haystackeditor.com/v1 sends `Authorization: Bearer <token>` (docs/agents "HTTP API").'
  header: Authorization
  how_to_obtain: '`haystack login` signs in through GitHub''s device flow (a code entered at github.com/login/device, per the CLI README); `haystack login --headless` gives a long-lived token for CI and agents.'
  in: header
  name: bearerToken
  non_interactive: '`haystack login --headless` (long-lived token for CI and agents); `haystack login --no-wait --json` returns verificationUri and userCode for an agent to relay.'
  scheme: bearer
  type: http
slug: haystack-sh-authentication
source_filename: haystack-sh-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://haystack.sh/docs/agents\ndocs: https://haystack.sh/docs/agents\nschemes:\n- name: bearerToken\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'Every request to https://haystackeditor.com/v1 sends `Authorization: Bearer <token>` (docs/agents \"HTTP API\").'\n  how_to_obtain: '`haystack login` signs in through GitHub''s device flow (a code entered at github.com/login/device, per the CLI README); `haystack login --headless` gives a long-lived token for CI and agents.'\n  non_interactive: '`haystack login --headless` (long-lived token for CI and agents); `haystack login --no-wait --json` returns verificationUri and userCode for an agent to relay.'\ninteractive_login:\n  flow: GitHub device authorization (OAuth device flow against GitHub, not a Haystack OAuth server)\n  source: https://haystack.sh/agents.md\n  note: The code expires \"about 15 minutes after step 4 began\" (agents.md\
  \ step 4).\ngithub_app:\n  name: Haystack GitHub App (haystack-code-reviewer-pr-hook)\n  install_url: https://github.com/apps/haystack-code-reviewer-pr-hook/installations/new\n  note: Required on the repository owner (needs an owner admin); `haystack init` exits 5 `app-required` without it. Changelog Jun 22 2026 says every GitHub read and write runs on GitHub App installation tokens.\nother_credentials:\n- name: telemetry ingest token\n  note: Minted by the user with `haystack telemetry token --repo <owner/name>`, which prints three variables to set in production's server environment; agents are told never to run it (agents.md step 7).\nscopes: none documented\n"
source_yaml_url: https://artifacts.apis.io/haystack-sh/authentication/haystack-sh-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Developer Tools
- AI Agents
- Coding Agents
- Testing
- Verification
- CLI
---
