---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stashbase-dev-openapi-generated.yml
  format: yaml
  label: Stashbase API
  slug: stashbase-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashbase-dev/openapi/_ae-authored/stashbase-dev-openapi-generated.yml
auth_types: []
description: Authentication schemes published for Stashbase
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Stashbase Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stashbase declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Stashbase
provider_slug: stashbase-dev
scheme_count: 1
schemes:
- evidence: Use an API key in the `Authorization` header with the `Bearer` scheme.
  header: Authorization
  how_to_obtain: Generate personal API Key via the web dashboard navigating to API Keys → Personal → Add new.
  location: header
  name: Personal API Key
  type: http-bearer
slug: stashbase-dev-authentication
source_filename: stashbase-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.stashbase.dev/platform/api/personal-api-key-access.mdx
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.stashbase.dev/platform/api/personal-api-key-access.mdx\nsources:\n- https://docs.stashbase.dev/platform/api/personal-api-key-access.mdx\n- https://docs.stashbase.dev/agents/personal-credentials.mdx\n- https://docs.stashbase.dev/platform/secrets/mcp/clients.mdx\n- https://docs.stashbase.dev/cli.mdx\ndescription: Authentication schemes published for Stashbase\nschemes:\n- type: http-bearer\n  name: Personal API Key\n  evidence: Use an API key in the `Authorization` header with the `Bearer` scheme.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate personal API Key via the web dashboard navigating to API Keys → Personal → Add new.\ndocs: https://docs.stashbase.dev/platform/api/personal-api-key-access.mdx\n"
source_yaml_url: https://artifacts.apis.io/stashbase-dev/authentication/stashbase-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Platform
- Security
- Automation
- Artificial Intelligence
- Sandbox
---
