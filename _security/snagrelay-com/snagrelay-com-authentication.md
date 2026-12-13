---
anonymous_access: false
api_key_in: []
api_specs:
- filename: snagrelay-com-openapi-generated.yml
  format: yaml
  label: SnagRelay API
  slug: snagrelay-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snagrelay-com/openapi/_ae-authored/snagrelay-com-openapi-generated.yml
auth_types: []
description: Authentication methods for SnagRelay as documented.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SnagRelay Authentication
name_suffix: Authentication
oauth_flows: []
overview: SnagRelay declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: SnagRelay
provider_slug: snagrelay-com
scheme_count: 3
schemes:
- evidence: 'Your agent signs in with OAuth 2.1 (PKCE) : it opens a SnagRelay page, you click Allow , and it''s connected.'
  flows:
  - authorization_code
  how_to_obtain: Click Allow in the browser when the agent initiates sign‑in from the project's Agent tab.
  name: Agent OAuth
  type: oauth2
- evidence: You can also use one as a Bearer header with an MCP client that doesn't support OAuth.
  header: Authorization
  how_to_obtain: Create a token under Account → API tokens and copy it when shown.
  location: header
  name: Account API token
  type: http-bearer
- evidence: Found on the project's Install tab
  how_to_obtain: Created on the project's Install tab and embedded in the script URL.
  location: url
  name: Project API key
  type: apiKey
slug: snagrelay-com-authentication
source_filename: snagrelay-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.snagrelay.com/docs/project-setup/agent
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.snagrelay.com/docs/project-setup/agent\nsources:\n- https://docs.snagrelay.com/docs/project-setup/agent\n- https://docs.snagrelay.com/docs/account-billing/api-keys-and-mcp-tokens\n- https://docs.snagrelay.com/docs/account-billing\n- https://docs.snagrelay.com/docs/getting-started/quick-start\ndescription: Authentication methods for SnagRelay as documented.\nschemes:\n- type: oauth2\n  name: Agent OAuth\n  evidence: 'Your agent signs in with OAuth 2.1 (PKCE) : it opens a SnagRelay page, you click Allow , and it''s connected.'\n  flows:\n  - authorization_code\n  how_to_obtain: Click Allow in the browser when the agent initiates sign‑in from the project's Agent tab.\n- type: http-bearer\n  name: Account API token\n  evidence: You can also use one as a Bearer header with an MCP client that doesn't support OAuth.\n  location: header\n  header: Authorization\n  how_to_obtain:\
  \ Create a token under Account → API tokens and copy it when shown.\n- type: apiKey\n  name: Project API key\n  evidence: Found on the project's Install tab\n  location: url\n  how_to_obtain: Created on the project's Install tab and embedded in the script URL.\ndocs: https://docs.snagrelay.com/docs/project-setup/agent\n"
source_yaml_url: https://artifacts.apis.io/snagrelay-com/authentication/snagrelay-com-authentication.yml
summary_line: 3 schemes
tags:
- Bug Reporting
- QA Tools
- UAT
- Issue Tracker Integration
- Chrome Extension
- WordPress Plugin
- No‑code Reporting
---
