---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Megalania Authentication
name_suffix: Authentication
oauth_flows: []
overview: Megalania declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Megalania
provider_slug: megalania-io
scheme_count: 1
schemes:
- description: 'API key sent as Authorization: Bearer <key>; the SDKs and CLI read it from MEG_API_KEY.'
  env_var: MEG_API_KEY
  hosts:
  - https://get.megalania.io
  - https://api.megalania.io
  scheme: bearer
  type: http
slug: megalania-io-authentication
source_filename: megalania-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Megalania authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://github.com/megalania/megalania-python/blob/main/megalania/__init__.py ; https://github.com/megalania/megalania-python/blob/main/README.md\nschemes:\n- type: http\n  scheme: bearer\n  description: 'API key sent as Authorization: Bearer <key>; the SDKs and CLI read it from MEG_API_KEY.'\n  env_var: MEG_API_KEY\n  hosts:\n  - https://get.megalania.io\n  - https://api.megalania.io\nnote: Key provisioning and docs pages live on docs.megalania.io, which did not resolve in DNS on 2026-12-25.\n"
source_yaml_url: https://artifacts.apis.io/megalania-io/authentication/megalania-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Web Scraping
- Crawling
- Data Extraction
- MCP
- AI Agents
- Monitoring
---
