---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Random Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Random Labs declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Random Labs
provider_slug: random-labs
scheme_count: 3
schemes:
- description: On a fresh launch, Slate requires authentication with Random Labs. Press Enter to begin device authorization, then complete the browser flow with the code shown in the terminal.
  name: device-authorization
  type: oauth2-device-flow
- description: Skip the authentication dialog on launch
  env_var: SLATE_API_KEY
  in: environment
  name: slate-api-key
  type: apiKey
- description: Basic auth password for server attach (slate attach --password), for a self-run slate serve instance.
  env_var: SLATE_SERVER_PASSWORD
  name: server-basic-auth
  scheme: basic
  type: http
slug: random-labs-authentication
source_filename: random-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Random Labs authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource:\n- https://docs.randomlabs.ai/en/getting-started/quickstart.md\n- https://docs.randomlabs.ai/en/using-slate/configuration.md\ndocs: https://docs.randomlabs.ai/en/getting-started/quickstart\nschemes:\n- name: device-authorization\n  type: oauth2-device-flow\n  description: On a fresh launch, Slate requires authentication with Random Labs. Press Enter to begin device authorization, then complete the browser flow with the code shown in the terminal.\n- name: slate-api-key\n  type: apiKey\n  in: environment\n  env_var: SLATE_API_KEY\n  description: Skip the authentication dialog on launch\n- name: server-basic-auth\n  type: http\n  scheme: basic\n  env_var: SLATE_SERVER_PASSWORD\n  description: Basic auth password for server attach (slate attach --password), for a self-run slate serve instance.\nnote: These authenticate the Slate CLI to Random Labs; no public REST API or OpenAPI is published.\n"
source_yaml_url: https://artifacts.apis.io/random-labs/authentication/random-labs-authentication.yml
summary_line: 3 schemes
tags:
- AI Agents
- Swarm Orchestration
- Coding Agents
- Developer Tools
- CLI
- Artificial Intelligence
---
