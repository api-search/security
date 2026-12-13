---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for SEO Skill
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SEO Skill Authentication
name_suffix: Authentication
oauth_flows: []
overview: SEO Skill declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: SEO Skill
provider_slug: seoskill-dev
scheme_count: 3
schemes:
- evidence: A header wins over a saved key. Headers suit cloud agents and CI, where nothing should be saved.
  header: X-DataForSEO-Login
  location: header
  name: DataForSEO
  type: apiKey
- evidence: A header wins over a saved key. Headers suit cloud agents and CI, where nothing should be saved.
  header: X-DataForSEO-Password
  location: header
  name: DataForSEO
  type: apiKey
- evidence: Clients such as Claude Code, Codex, Cursor and VS Code can send headers with each request.
  header: X-Ahrefs-Key
  location: header
  name: Ahrefs
  type: apiKey
slug: seoskill-dev-authentication
source_filename: seoskill-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://seoskill.dev/docs/keys.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://seoskill.dev/docs/keys.md\nsources:\n- https://seoskill.dev/docs/keys.md\n- https://seoskill.dev/docs/keys\n- https://seoskill.dev/docs/getting-started.md\n- https://seoskill.dev/docs/getting-started\ndescription: Authentication methods for SEO Skill\nschemes:\n- type: apiKey\n  name: DataForSEO\n  evidence: A header wins over a saved key. Headers suit cloud agents and CI, where nothing should be saved.\n  location: header\n  header: X-DataForSEO-Login\n- type: apiKey\n  name: DataForSEO\n  evidence: A header wins over a saved key. Headers suit cloud agents and CI, where nothing should be saved.\n  location: header\n  header: X-DataForSEO-Password\n- type: apiKey\n  name: Ahrefs\n  evidence: Clients such as Claude Code, Codex, Cursor and VS Code can send headers with each request.\n  location: header\n  header: X-Ahrefs-Key\nnote: OAuth2 flows are not documented on the provided\
  \ pages.\ndocs: https://seoskill.dev/docs/keys.md\n"
source_yaml_url: https://artifacts.apis.io/seoskill-dev/authentication/seoskill-dev-authentication.yml
summary_line: 3 schemes
tags:
- SEO
- Automation
- Artificial Intelligence
- Marketing
- Software-as-a-Service
---
