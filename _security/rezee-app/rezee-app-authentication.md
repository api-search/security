---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rezee-app-openapi-generated.yml
  format: yaml
  label: Rezee API
  slug: rezee-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezee-app/openapi/_ae-authored/rezee-app-openapi-generated.yml
auth_types: []
description: Authentication schemes for Rezee API and Git access
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rezee Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rezee declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rezee
provider_slug: rezee-app
scheme_count: 1
schemes:
- evidence: 'Using one # the API

    $ curl -H "Authorization: Bearer reze_pat_..." \ https://api.rezee.app/api/workspaces'
  header: Authorization
  how_to_obtain: Create a token via Settings → Tokens or with the CLI command `rezee token create`.
  location: header
  name: Personal Access Token
  type: http-bearer
slug: rezee-app-authentication
source_filename: rezee-app-authentication.yml
source_heading: Authentication Profile
source_url: https://rezee.app/docs/tokens
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rezee.app/docs/tokens\nsources:\n- https://rezee.app/docs/tokens\n- https://rezee.app/blog/git-ssh-server-delegated-auth\n- https://rezee.app/blog/scoped-tokens-for-agents\n- https://rezee.app/docs/quickstart\ndescription: Authentication schemes for Rezee API and Git access\nschemes:\n- type: http-bearer\n  name: Personal Access Token\n  evidence: 'Using one # the API\n\n    $ curl -H \"Authorization: Bearer reze_pat_...\" \\ https://api.rezee.app/api/workspaces'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token via Settings → Tokens or with the CLI command `rezee token create`.\ndocs: https://rezee.app/docs/tokens\n"
source_yaml_url: https://artifacts.apis.io/rezee-app/authentication/rezee-app-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Collaboration
- Project Management
- Software-as-a-Service
- Productivity
---
