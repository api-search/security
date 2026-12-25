---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CodeFizz Editor Agent Authentication
name_suffix: Authentication
oauth_flows: []
overview: CodeFizz Editor Agent declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CodeFizz Editor Agent
provider_slug: codefizz-dev
scheme_count: 2
schemes:
- command: cfa login
  description: Opens the browser so you approve this machine with your CodeFizz account; sign-in stored on disk and shared with the editor plugin.
  name: browser account login
  recommended: true
  type: device-approval
- command: cfa login --key CFA-XXXX-...
  description: Optional, for older cfa builds or recovery; the key is hidden under a collapsed "Legacy license key" control on the account page and can be regenerated if shared.
  format: CFA-XXXX-...
  name: legacy license key
  source: https://codefizz.dev/llms.txt
  type: apiKey
slug: codefizz-dev-authentication
source_filename: codefizz-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://codefizz.dev/docs/license\ndocs: https://codefizz.dev/docs/license\nsummary: There is no hosted API to authenticate against; authentication licenses a machine. cfa login opens codefizz.dev in the browser where the user approves the code with the same CodeFizz account (Google, GitHub, Discord or email), and the editor plugin reads the same on-disk sign-in. A legacy license key (cfa login --key CFA-XXXX-...) remains for older builds or when the browser path is blocked. A paid license covers up to 5 machines; cfa logout frees one and cfa deactivate-all frees all.\nschemes:\n- name: browser account login\n  type: device-approval\n  command: cfa login\n  description: Opens the browser so you approve this machine with your CodeFizz account; sign-in stored on disk and shared with the editor plugin.\n  recommended: true\n- name: legacy license key\n  type: apiKey\n  command: cfa login --key CFA-XXXX-...\n  format: CFA-XXXX-...\n\
  \  description: Optional, for older cfa builds or recovery; the key is hidden under a collapsed \"Legacy license key\" control on the account page and can be regenerated if shared.\n  source: https://codefizz.dev/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/codefizz-dev/authentication/codefizz-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- AI Agents
- Unreal Engine
- Game Development
- Developer Tools
- CLI
---
