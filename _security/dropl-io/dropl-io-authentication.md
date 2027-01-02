---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dropl-io-collection-items-api-openapi.yml
  format: yaml
  label: Dropl Collection items API
  slug: dropl-io-collection-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-collection-items-api-openapi.yml
- filename: dropl-io-collections-api-openapi.yml
  format: yaml
  label: Dropl Collections API
  slug: dropl-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-collections-api-openapi.yml
- filename: dropl-io-device-sign-in-api-openapi.yml
  format: yaml
  label: Dropl Device sign-in API
  slug: dropl-io-device-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-device-sign-in-api-openapi.yml
- filename: dropl-io-embeds-api-openapi.yml
  format: yaml
  label: Dropl Embeds API
  slug: dropl-io-embeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-embeds-api-openapi.yml
- filename: dropl-io-feedback-api-openapi.yml
  format: yaml
  label: Dropl Feedback API
  slug: dropl-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-feedback-api-openapi.yml
- filename: dropl-io-meta-api-openapi.yml
  format: yaml
  label: Dropl Meta API
  slug: dropl-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-meta-api-openapi.yml
- filename: dropl-io-projects-api-openapi.yml
  format: yaml
  label: Dropl Projects API
  slug: dropl-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-projects-api-openapi.yml
- filename: dropl-io-showcases-api-openapi.yml
  format: yaml
  label: Dropl Showcases API
  slug: dropl-io-showcases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-showcases-api-openapi.yml
- filename: dropl-io-sites-api-openapi.yml
  format: yaml
  label: Dropl Sites API
  slug: dropl-io-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-sites-api-openapi.yml
- filename: dropl-io-uploads-api-openapi.yml
  format: yaml
  label: Dropl Uploads API
  slug: dropl-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-uploads-api-openapi.yml
- filename: dropl-io-usage-api-openapi.yml
  format: yaml
  label: Dropl Usage API
  slug: dropl-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-usage-api-openapi.yml
- filename: dropl-io-videos-api-openapi.yml
  format: yaml
  label: Dropl Videos API
  slug: dropl-io-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-videos-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Dropl Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dropl secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Dropl
provider_slug: dropl-io
scheme_count: 1
schemes:
- description: 'Scopes: `sites:read` (See your client sites), `sites:write` (Create client sites), `showcases:read` (See showcases and their categories), `showcases:write` (Create and edit showcases, categories, and tags), `videos:read` (See videos in your library), `media:write` (Upload photos and videos), `embed:read` (Get embed codes), `usage:read` (See storage and delivery usage), `collections:read` (See coll'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/dropl-io-openapi.yml
  type: http
slug: dropl-io-authentication
source_filename: dropl-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/dropl-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Scopes: `sites:read` (See your client sites), `sites:write` (Create client sites),\n    `showcases:read` (See showcases and their categories), `showcases:write` (Create and edit\n    showcases, categories, and tags), `videos:read` (See videos in your library), `media:write`\n    (Upload photos and videos), `embed:read` (Get embed codes), `usage:read` (See storage and\n    delivery usage), `collections:read` (See coll'\n  sources:\n  - openapi/dropl-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/dropl-io/authentication/dropl-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Video Hosting
- Media
- Galleries
- Content Management
- Web Design
- Agencies
- MCP
- AI Agents
---
