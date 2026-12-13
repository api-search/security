---
anonymous_access: false
api_key_in: []
api_specs:
- filename: skyvern-com-agent-api-openapi.yml
  format: yaml
  label: Skyvern Agent API
  slug: skyvern-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-agent-api-openapi.yml
- filename: skyvern-com-agents-api-openapi.yml
  format: yaml
  label: Skyvern Agents API
  slug: skyvern-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-agents-api-openapi.yml
- filename: skyvern-com-artifacts-api-openapi.yml
  format: yaml
  label: Skyvern Artifacts API
  slug: skyvern-com-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-artifacts-api-openapi.yml
- filename: skyvern-com-browser-profiles-api-openapi.yml
  format: yaml
  label: Skyvern Browser Profiles API
  slug: skyvern-com-browser-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-browser-profiles-api-openapi.yml
- filename: skyvern-com-browser-sessions-api-openapi.yml
  format: yaml
  label: Skyvern Browser Sessions API
  slug: skyvern-com-browser-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-browser-sessions-api-openapi.yml
- filename: skyvern-com-credentials-api-openapi.yml
  format: yaml
  label: Skyvern Credentials API
  slug: skyvern-com-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-credentials-api-openapi.yml
- filename: skyvern-com-custom-llms-api-openapi.yml
  format: yaml
  label: Skyvern Custom LLMs API
  slug: skyvern-com-custom-llms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-custom-llms-api-openapi.yml
- filename: skyvern-com-files-api-openapi.yml
  format: yaml
  label: Skyvern Files API
  slug: skyvern-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-files-api-openapi.yml
- filename: skyvern-com-folders-api-openapi.yml
  format: yaml
  label: Skyvern Folders API
  slug: skyvern-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-folders-api-openapi.yml
- filename: skyvern-com-recipes-api-openapi.yml
  format: yaml
  label: Skyvern Recipes API
  slug: skyvern-com-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-recipes-api-openapi.yml
- filename: skyvern-com-runs-api-openapi.yml
  format: yaml
  label: Skyvern Runs API
  slug: skyvern-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-runs-api-openapi.yml
- filename: skyvern-com-schedules-api-openapi.yml
  format: yaml
  label: Skyvern Schedules API
  slug: skyvern-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-schedules-api-openapi.yml
- filename: skyvern-com-scripts-api-openapi.yml
  format: yaml
  label: Skyvern Scripts API
  slug: skyvern-com-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-scripts-api-openapi.yml
- filename: skyvern-com-sdk-api-openapi.yml
  format: yaml
  label: Skyvern SDK API
  slug: skyvern-com-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-sdk-api-openapi.yml
- filename: skyvern-com-server-api-openapi.yml
  format: yaml
  label: Skyvern Server API
  slug: skyvern-com-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-server-api-openapi.yml
- filename: skyvern-com-tags-api-openapi.yml
  format: yaml
  label: Skyvern Tags API
  slug: skyvern-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-tags-api-openapi.yml
auth_types: []
description: Authentication methods for Skyvern API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Skyvern Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skyvern declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Skyvern
provider_slug: skyvern-com
scheme_count: 2
schemes:
- evidence: 'Send the key in the x-api-key header:'
  header: x-api-key
  how_to_obtain: Generate the key in Settings → API keys in the Skyvern app.
  location: header
  name: API Key
  type: apiKey
- authorize_url: https://api.skyvern.com/oauth/authorize
  evidence: Skyvern Cloud is an OAuth 2.0 authorization server, backed by Clerk.
  flows:
  - authorization_code
  how_to_obtain: Clients that support MCP OAuth discovery register themselves and open a browser to sign in; other clients can read the discovery metadata at https://api.skyvern.com/.well-known/oauth-authorization-server.
  name: OAuth 2.0
  scopes:
  - openid
  - profile
  - email
  - public_metadata
  - private_metadata
  - offline_access
  - user:org:read
  type: oauth2
slug: skyvern-com-authentication
source_filename: skyvern-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.skyvern.com/docs/cloud/account#permissions
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.skyvern.com/docs/cloud/account#permissions\nsources:\n- https://www.skyvern.com/docs/cloud/account#permissions\n- https://www.skyvern.com/docs/cloud/account\n- https://www.skyvern.com/docs/credentials\n- https://www.skyvern.com/docs/api-reference/credentials/send-totp-code\ndescription: Authentication methods for Skyvern API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Send the key in the x-api-key header:'\n  location: header\n  header: x-api-key\n  how_to_obtain: Generate the key in Settings → API keys in the Skyvern app.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: Skyvern Cloud is an OAuth 2.0 authorization server, backed by Clerk.\n  flows:\n  - authorization_code\n  authorize_url: https://api.skyvern.com/oauth/authorize\n  scopes:\n  - openid\n  - profile\n  - email\n  - public_metadata\n  - private_metadata\n  - offline_access\n  - user:org:read\n\
  \  how_to_obtain: Clients that support MCP OAuth discovery register themselves and open a browser to sign in; other clients can read the discovery\n    metadata at https://api.skyvern.com/.well-known/oauth-authorization-server.\ndocs: https://www.skyvern.com/docs/cloud/account#permissions\n"
source_yaml_url: https://artifacts.apis.io/skyvern-com/authentication/skyvern-com-authentication.yml
summary_line: 2 schemes
tags:
- Browser Automation
- AI Agents
- Data Extraction
- Document Processing
- Form Filling
- Testing & QA
- SDK
- Enterprise Security
---
