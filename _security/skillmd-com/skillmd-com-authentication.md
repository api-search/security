---
anonymous_access: true
api_key_in: []
api_specs:
- filename: skillmd-com-health-api-openapi.yml
  format: yaml
  label: Skill.md Health API
  slug: skillmd-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillmd-com/openapi/skillmd-com-health-api-openapi.yml
- filename: skillmd-com-search-api-openapi.yml
  format: yaml
  label: Skill.md Search API
  slug: skillmd-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillmd-com/openapi/skillmd-com-search-api-openapi.yml
- filename: skillmd-com-skills-api-openapi.yml
  format: yaml
  label: Skill.md Skills API
  slug: skillmd-com-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillmd-com/openapi/skillmd-com-skills-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Skill.md Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skill.md declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Skill.md
provider_slug: skillmd-com
scheme_count: 2
schemes:
- applies_to:
  - health
  - listSkills
  - getSkill
  - searchSkills
  evidence: '"Only publish requires a token. Every other command works unauthenticated." (docs/cli); a GET of https://api.skillmd.com/v1/search returned 200 with no credentials on 2026-11-30.'
  name: none
  type: none
- applies_to:
  - publish
  - skillmd_list_saved
  evidence: '"Set SKILLMD_TOKEN as an environment variable on the server process to pass a bearer token" (docs/mcp); "skillmd login --token sk_live_xxxxx --api https://api.skillmd.com" (docs/cli).'
  in: header
  name: personal-access-token
  note: The publish endpoint itself is not in the published OpenAPI and was not called.
  obtain: skillmd login (browser device-code approval since CLI v1.3.13) or --token / SKILLMD_TOKEN
  scheme: bearer
  storage: ~/.skillmd/config.json with file mode 0600; a stored token records the API base it was saved for and is only ever sent there
  token_example_prefix: sk_live_
  type: http
slug: skillmd-com-authentication
source_filename: skillmd-com-authentication.yml
source_heading: Authentication Profile
source_url: https://skillmd.com/docs/cli
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skillmd.com/docs/cli\ndocs: https://skillmd.com/docs/cli\nsources:\n- https://skillmd.com/docs/cli\n- https://skillmd.com/docs/mcp\nname: Skill.md authentication\nsummary: The public read API (search, list, skill detail, raw SKILL.md) is unauthenticated; the OpenAPI at openapi/skillmd-com-openapi.yml declares no securitySchemes. A personal access token is needed only for publishing (CLI) and for the MCP tool skillmd_list_saved.\nschemes:\n- name: none\n  type: none\n  applies_to: [health, listSkills, getSkill, searchSkills]\n  evidence: '\"Only publish requires a token. Every other command works unauthenticated.\" (docs/cli); a GET of https://api.skillmd.com/v1/search returned 200 with no credentials on 2026-11-30.'\n- name: personal-access-token\n  type: http\n  scheme: bearer\n  in: header\n  applies_to: [publish, skillmd_list_saved]\n  token_example_prefix: sk_live_\n  obtain: skillmd login (browser device-code approval\
  \ since CLI v1.3.13) or --token / SKILLMD_TOKEN\n  storage: ~/.skillmd/config.json with file mode 0600; a stored token records the API base it was saved for and is only ever sent there\n  evidence: '\"Set SKILLMD_TOKEN as an environment variable on the server process to pass a bearer token\" (docs/mcp); \"skillmd login --token sk_live_xxxxx --api https://api.skillmd.com\" (docs/cli).'\n  note: The publish endpoint itself is not in the published OpenAPI and was not called.\n"
source_yaml_url: https://artifacts.apis.io/skillmd-com/authentication/skillmd-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Agent Skills
- AI Agents
- Registry
- MCP
- Developer Tools
- Claude Code
---
