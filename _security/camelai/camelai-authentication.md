---
anonymous_access: false
api_key_in: []
api_specs:
- filename: camelai-openapi-generated.yml
  format: yaml
  label: camelAI API
  slug: camelai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camelai/openapi/_ae-authored/camelai-openapi-generated.yml
auth_types: []
description: camelRun v2 authentication methods
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: camelAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: camelAI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: camelAI
provider_slug: camelai
scheme_count: 2
schemes:
- evidence: 'Self-hosted and platform operators supply X-Admin-Key: <ADMIN_SECRET> on bootstrap and credit‑grant routes.'
  header: X-Admin-Key
  how_to_obtain: Provided to operators for admin actions
  location: header
  name: Operator admin key
  type: apiKey
- evidence: 'camelRun signs a 2‑minute EdDSA (Ed25519) JWT in Authorization: Bearer <jwt>.'
  header: Authorization
  how_to_obtain: Generated automatically for tool calls
  location: header
  name: Runtime tool identity JWT
  type: http-bearer
slug: camelai-authentication
source_filename: camelai-authentication.yml
source_heading: Authentication Profile
source_url: https://camelai.com/docs/camelrun/authentication
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://camelai.com/docs/camelrun/authentication\nsources:\n- https://camelai.com/docs/camelrun/authentication\n- https://camelai.com/docs/camelrun/quickstart\n- https://camelai.com/docs/self-hosting/authentication\n- https://camelai.com/docs/getting-started/overview\ndescription: camelRun v2 authentication methods\nschemes:\n- type: apiKey\n  name: Operator admin key\n  evidence: 'Self-hosted and platform operators supply X-Admin-Key: <ADMIN_SECRET> on bootstrap and credit‑grant routes.'\n  location: header\n  header: X-Admin-Key\n  how_to_obtain: Provided to operators for admin actions\n- type: http-bearer\n  name: Runtime tool identity JWT\n  evidence: 'camelRun signs a 2‑minute EdDSA (Ed25519) JWT in Authorization: Bearer <jwt>.'\n  location: header\n  header: Authorization\n  how_to_obtain: Generated automatically for tool calls\ndocs: https://camelai.com/docs/camelrun/authentication\n\
  note: 3 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/camelai/authentication/camelai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Open Source
- Agent Hosting
- Cloud
- Developer Tools
---
