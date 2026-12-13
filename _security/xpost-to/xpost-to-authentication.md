---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xpost-to-openapi-generated.yml
  format: yaml
  label: xpost API
  slug: xpost-to-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpost-to/openapi/_ae-authored/xpost-to-openapi-generated.yml
auth_types: []
description: Authentication for xpost API uses a Bearer token sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: xpost Authentication
name_suffix: Authentication
oauth_flows: []
overview: xpost declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: xpost
provider_slug: xpost-to
scheme_count: 1
schemes:
- evidence: '-H "Authorization: Bearer xp_live_YOUR_KEY"'
  header: Authorization
  how_to_obtain: Create an agent API key in Dashboard → AI agent → create a key with agent checked.
  location: header
  name: Bearer token
  type: http-bearer
slug: xpost-to-authentication
source_filename: xpost-to-authentication.yml
source_heading: Authentication Profile
source_url: https://xpost.to/docs
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://xpost.to/docs\nsources:\n- https://xpost.to/docs\ndescription: Authentication for xpost API uses a Bearer token sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: '-H \"Authorization: Bearer xp_live_YOUR_KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an agent API key in Dashboard → AI agent → create a key with agent checked.\nnote: No other authentication schemes or OAuth flows are documented on the page.\ndocs: https://xpost.to/docs\n"
source_yaml_url: https://artifacts.apis.io/xpost-to/authentication/xpost-to-authentication.yml
summary_line: 1 scheme
tags:
- Social Media
- Automation
- AI Agents
- Marketing
- Software-as-a-Service
---
