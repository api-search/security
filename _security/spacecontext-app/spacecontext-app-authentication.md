---
anonymous_access: false
api_key_in: []
api_specs:
- filename: spacecontext-app-agent-api-openapi.yml
  format: yaml
  label: Space Context Agent API
  slug: spacecontext-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-agent-api-openapi.yml
- filename: spacecontext-app-auth-api-openapi.yml
  format: yaml
  label: Space Context Auth API
  slug: spacecontext-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-auth-api-openapi.yml
- filename: spacecontext-app-capture-profiles-api-openapi.yml
  format: yaml
  label: Space Context Capture Profiles API
  slug: spacecontext-app-capture-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-capture-profiles-api-openapi.yml
- filename: spacecontext-app-frames-api-openapi.yml
  format: yaml
  label: Space Context Frames API
  slug: spacecontext-app-frames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-frames-api-openapi.yml
- filename: spacecontext-app-me-api-openapi.yml
  format: yaml
  label: Space Context Me API
  slug: spacecontext-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-me-api-openapi.yml
- filename: spacecontext-app-media-api-openapi.yml
  format: yaml
  label: Space Context Media API
  slug: spacecontext-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-media-api-openapi.yml
- filename: spacecontext-app-openapi-json-api-openapi.yml
  format: yaml
  label: Space Context Openapi.json API
  slug: spacecontext-app-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-openapi-json-api-openapi.yml
- filename: spacecontext-app-scans-api-openapi.yml
  format: yaml
  label: Space Context Scans API
  slug: spacecontext-app-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-scans-api-openapi.yml
- filename: spacecontext-app-search-api-openapi.yml
  format: yaml
  label: Space Context Search API
  slug: spacecontext-app-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-search-api-openapi.yml
- filename: spacecontext-app-space-context-api-api-openapi.yml
  format: yaml
  label: Space Context Space Context API
  slug: spacecontext-app-space-context-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-space-context-api-api-openapi.yml
- filename: spacecontext-app-spaces-api-openapi.yml
  format: yaml
  label: Space Context Spaces API
  slug: spacecontext-app-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-spaces-api-openapi.yml
- filename: spacecontext-app-wallet-api-openapi.yml
  format: yaml
  label: Space Context Wallet API
  slug: spacecontext-app-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacecontext-app/openapi/spacecontext-app-wallet-api-openapi.yml
auth_types: []
description: Authentication schemes for Space Context API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Space Context Authentication
name_suffix: Authentication
oauth_flows: []
overview: Space Context declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Space Context
provider_slug: spacecontext-app
scheme_count: 1
schemes:
- evidence: 'Every call to the API, the CLI and the SDK uses an API key, sent as a bearer token:'
  header: Authorization
  how_to_obtain: Create keys in the console under API keys.
  location: header
  name: API key
  scopes:
  - spaces:read
  - scans:read
  - scans:write
  - spaces:sensitive
  type: http-bearer
slug: spacecontext-app-authentication
source_filename: spacecontext-app-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.spacecontext.app/docs/account/api-keys.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.spacecontext.app/docs/account/api-keys.md\nsources:\n- https://developers.spacecontext.app/docs/account/api-keys.md\n- https://developers.spacecontext.app/docs/account/api-keys/\n- https://developers.spacecontext.app/docs/quickstart.md\n- https://developers.spacecontext.app/docs/setup.md\ndescription: Authentication schemes for Space Context API\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'Every call to the API, the CLI and the SDK uses an API key, sent as a bearer token:'\n  location: header\n  header: Authorization\n  scopes:\n  - spaces:read\n  - scans:read\n  - scans:write\n  - spaces:sensitive\n  how_to_obtain: Create keys in the console under API keys.\ndocs: https://developers.spacecontext.app/docs/account/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/spacecontext-app/authentication/spacecontext-app-authentication.yml
summary_line: 1 scheme
tags:
- Home Inventory
- Real Estate
- Insurance
- AI Agents
- Facilities
---
