---
anonymous_access: false
api_key_in: []
auth_types: []
description: Project API keys are sent as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Phonebox Authentication
name_suffix: Authentication
oauth_flows: []
overview: Phonebox declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Phonebox
provider_slug: phonebox-dev
scheme_count: 1
schemes:
- evidence: 'Every request to the API, the CLI, the SDK and the MCP server authenticates with a project API key, sent as a bearer token:'
  header: Authorization
  how_to_obtain: Create a key in the console under API keys or run `phonebox setup`, which generates an Agent key.
  location: header
  name: Project API key
  type: http-bearer
slug: phonebox-dev-authentication
source_filename: phonebox-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://phonebox.dev/docs-markdown/getting-started/authentication
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://phonebox.dev/docs-markdown/getting-started/authentication\nsources:\n- https://phonebox.dev/docs-markdown/getting-started/authentication\n- https://phonebox.dev/docs/getting-started/authentication\n- https://phonebox.dev/docs/api-reference\n- https://phonebox.dev/docs-markdown/getting-started/quickstart\ndescription: Project API keys are sent as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Project API key\n  evidence: 'Every request to the API, the CLI, the SDK and the MCP server authenticates with a project API key, sent as a bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the console under API keys or run `phonebox setup`, which generates an Agent key.\ndocs: https://phonebox.dev/docs-markdown/getting-started/authentication\n"
source_yaml_url: https://artifacts.apis.io/phonebox-dev/authentication/phonebox-dev-authentication.yml
summary_line: 1 scheme
tags:
- Cloud
- Artificial Intelligence
- Android
- Phone
- Developers
---
