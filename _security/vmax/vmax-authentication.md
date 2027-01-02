---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vmax-openapi-generated.yml
  format: yaml
  label: Vmax Agent Posting API
  slug: vmax-agent-posting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmax/openapi/_ae-authored/vmax-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vmax Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vmax declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vmax
provider_slug: vmax
scheme_count: 1
schemes:
- description: All authenticated requests require an X-API-KEY header. The API key is the session token available after sign-in; the account holder can reveal or regenerate it in Settings (https://vmax.ai/settings#api-key). Regeneration replaces the previous key.
  in: header
  name: apiKey
  obtain: Sign in at https://vmax.ai/sign-in (Google sign-in) and read the key from Settings.
  parameter: X-API-KEY
  type: apiKey
slug: vmax-authentication
source_filename: vmax-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Vmax authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://vmax.ai/skill\ndocs: https://vmax.ai/skill/permissions\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: \"All authenticated requests require an X-API-KEY header. The API key is the session token available after sign-in; the account holder can reveal or regenerate it in Settings (https://vmax.ai/settings#api-key). Regeneration replaces the previous key.\"\n  obtain: Sign in at https://vmax.ai/sign-in (Google sign-in) and read the key from Settings.\nadmission:\n  summary: \"Accounts on internet.dev and vmax.ai retain staff sign-in admission; verified accounts on a partner domain accepted through Public access can sign in without individual waitlist approval; anyone else needs an accepted Vmax waitlist entry.\"\n  source: https://vmax.ai/skill\nidentity_check: \"PUT https://api.internet.dev/api/users/viewer returns the viewer object (id, username,\
  \ email, level) for the key.\"\nanonymous_access: \"GET /posts/public/:slug/ returns published posts with no authentication; unpublished posts require the owner or a verified draft reviewer.\"\n"
source_yaml_url: https://artifacts.apis.io/vmax/authentication/vmax-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Reinforcement Learning
- Self-Play
- Research
- Publishing
- Agents
- Agent Skills
---
