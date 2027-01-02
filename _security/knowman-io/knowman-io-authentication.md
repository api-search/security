---
anonymous_access: false
api_key_in: []
api_specs:
- filename: knowman-io-ask-api-openapi.yml
  format: yaml
  label: KnowMan Ask API
  slug: knowman-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-ask-api-openapi.yml
- filename: knowman-io-auth-api-openapi.yml
  format: yaml
  label: KnowMan Auth API
  slug: knowman-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-auth-api-openapi.yml
- filename: knowman-io-feeds-api-openapi.yml
  format: yaml
  label: KnowMan Feeds API
  slug: knowman-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-feeds-api-openapi.yml
- filename: knowman-io-folders-api-openapi.yml
  format: yaml
  label: KnowMan Folders API
  slug: knowman-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-folders-api-openapi.yml
- filename: knowman-io-highlights-api-openapi.yml
  format: yaml
  label: KnowMan Highlights API
  slug: knowman-io-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-highlights-api-openapi.yml
- filename: knowman-io-items-api-openapi.yml
  format: yaml
  label: KnowMan Items API
  slug: knowman-io-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-items-api-openapi.yml
- filename: knowman-io-memories-api-openapi.yml
  format: yaml
  label: KnowMan Memories API
  slug: knowman-io-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-memories-api-openapi.yml
- filename: knowman-io-newsletters-api-openapi.yml
  format: yaml
  label: KnowMan Newsletters API
  slug: knowman-io-newsletters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-newsletters-api-openapi.yml
- filename: knowman-io-onboarding-api-openapi.yml
  format: yaml
  label: KnowMan Onboarding API
  slug: knowman-io-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-onboarding-api-openapi.yml
- filename: knowman-io-pages-api-openapi.yml
  format: yaml
  label: KnowMan Pages API
  slug: knowman-io-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-pages-api-openapi.yml
- filename: knowman-io-projects-api-openapi.yml
  format: yaml
  label: KnowMan Projects API
  slug: knowman-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-projects-api-openapi.yml
- filename: knowman-io-search-api-openapi.yml
  format: yaml
  label: KnowMan Search API
  slug: knowman-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-search-api-openapi.yml
- filename: knowman-io-skills-api-openapi.yml
  format: yaml
  label: KnowMan Skills API
  slug: knowman-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-skills-api-openapi.yml
- filename: knowman-io-suggestions-api-openapi.yml
  format: yaml
  label: KnowMan Suggestions API
  slug: knowman-io-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-suggestions-api-openapi.yml
- filename: knowman-io-system-api-openapi.yml
  format: yaml
  label: KnowMan System API
  slug: knowman-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-system-api-openapi.yml
- filename: knowman-io-tags-api-openapi.yml
  format: yaml
  label: KnowMan Tags API
  slug: knowman-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-tags-api-openapi.yml
- filename: knowman-io-telemetry-api-openapi.yml
  format: yaml
  label: KnowMan Telemetry API
  slug: knowman-io-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-telemetry-api-openapi.yml
- filename: knowman-io-user-settings-api-openapi.yml
  format: yaml
  label: KnowMan User Settings API
  slug: knowman-io-user-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-user-settings-api-openapi.yml
- filename: knowman-io-webhooks-api-openapi.yml
  format: yaml
  label: KnowMan Webhooks API
  slug: knowman-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-webhooks-api-openapi.yml
- filename: knowman-io-zerotabs-api-openapi.yml
  format: yaml
  label: KnowMan Zero Tabs API
  slug: knowman-io-zerotabs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knowman-io/openapi/knowman-io-zerotabs-api-openapi.yml
auth_types: []
description: Authentication methods for KnowMan as described in the documentation.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: KnowMan Authentication
name_suffix: Authentication
oauth_flows: []
overview: KnowMan declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: KnowMan
provider_slug: knowman-io
scheme_count: 2
schemes:
- evidence: It talks to KnowMan's HTTP API with a Bearer key in the environment variable KNOWMAN_API_KEY ; keys look like km_... and are created at Settings > Connections > Connect an AI agent.
  header: Authorization
  how_to_obtain: Create an API key in KnowMan settings (Settings > Connections > Connect an AI agent) and use it as a Bearer token.
  location: header
  name: KnowMan API Key
  type: http-bearer
- evidence: 'hosted remote server at https://api.knowman.io/mcp, reachable with OAuth sign-in or an API key sent as Authorization: Bearer <key>'
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Sign in through the KnowMan consent page using OAuth.
  location: header
  name: KnowMan OAuth
  type: oauth2
slug: knowman-io-authentication
source_filename: knowman-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.knowman.io/guides/cursor-memory
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.knowman.io/guides/cursor-memory\nsources:\n- https://www.knowman.io/guides/cursor-memory\n- https://www.knowman.io/guides/jetbrains-memory\n- https://www.knowman.io/integrations/claude-code\n- https://www.knowman.io/integrations/claude-desktop\ndescription: Authentication methods for KnowMan as described in the documentation.\nschemes:\n- type: http-bearer\n  name: KnowMan API Key\n  evidence: It talks to KnowMan's HTTP API with a Bearer key in the environment variable KNOWMAN_API_KEY ; keys look like km_... and are created\n    at Settings > Connections > Connect an AI agent.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in KnowMan settings (Settings > Connections > Connect an AI agent) and use it as a Bearer token.\n- type: oauth2\n  name: KnowMan OAuth\n  evidence: 'hosted remote server at https://api.knowman.io/mcp, reachable with\
  \ OAuth sign-in or an API key sent as Authorization: Bearer <key>'\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  how_to_obtain: Sign in through the KnowMan consent page using OAuth.\ndocs: https://www.knowman.io/guides/cursor-memory\n"
source_yaml_url: https://artifacts.apis.io/knowman-io/authentication/knowman-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Knowledge Base
- Artificial Intelligence
- Bookmarks
- Read Later
- MCP
- AI Agents
- Productivity
---
