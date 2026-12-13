---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tuqo-ru-access-api-openapi.yml
  format: yaml
  label: Tuqo Access API
  slug: tuqo-ru-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-access-api-openapi.yml
- filename: tuqo-ru-autoreply-api-openapi.yml
  format: yaml
  label: Tuqo Autoreply API
  slug: tuqo-ru-autoreply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-autoreply-api-openapi.yml
- filename: tuqo-ru-blobs-api-openapi.yml
  format: yaml
  label: Tuqo Blobs API
  slug: tuqo-ru-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-blobs-api-openapi.yml
- filename: tuqo-ru-content-api-openapi.yml
  format: yaml
  label: Tuqo Content API
  slug: tuqo-ru-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-content-api-openapi.yml
- filename: tuqo-ru-deploys-api-openapi.yml
  format: yaml
  label: Tuqo Deploys API
  slug: tuqo-ru-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-deploys-api-openapi.yml
- filename: tuqo-ru-domains-api-openapi.yml
  format: yaml
  label: Tuqo Domains API
  slug: tuqo-ru-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-domains-api-openapi.yml
- filename: tuqo-ru-forms-api-openapi.yml
  format: yaml
  label: Tuqo Forms API
  slug: tuqo-ru-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-forms-api-openapi.yml
- filename: tuqo-ru-git-api-openapi.yml
  format: yaml
  label: Tuqo Git API
  slug: tuqo-ru-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-git-api-openapi.yml
- filename: tuqo-ru-members-api-openapi.yml
  format: yaml
  label: Tuqo Members API
  slug: tuqo-ru-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-members-api-openapi.yml
- filename: tuqo-ru-sites-api-openapi.yml
  format: yaml
  label: Tuqo Sites API
  slug: tuqo-ru-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-sites-api-openapi.yml
- filename: tuqo-ru-stats-api-openapi.yml
  format: yaml
  label: Tuqo Stats API
  slug: tuqo-ru-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-stats-api-openapi.yml
- filename: tuqo-ru-trash-api-openapi.yml
  format: yaml
  label: Tuqo Trash API
  slug: tuqo-ru-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-trash-api-openapi.yml
- filename: tuqo-ru-whoami-api-openapi.yml
  format: yaml
  label: Tuqo Whoami API
  slug: tuqo-ru-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-whoami-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Tuqo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tuqo secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Tuqo
provider_slug: tuqo-ru
scheme_count: 1
schemes:
- bearerFormat: tqk_<prefix>_<secret>
  description: 'Project API key in the `tqk_<prefix>_<secret>` format — issued in the panel app.tuqo.ru on the project''s “AI & API” tab (shown once). Passed in the `Authorization: Bearer tqk_...` header. Permissions are set per key by section — create_sites, delete_sites (true/false), code, content, leads, visitors, domains (none/view/edit), stats (none/view) — and by site (all project sites or selected ones); pr'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/tuqo-ru-openapi.json
  type: http
slug: tuqo-ru-authentication
source_filename: tuqo-ru-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tuqo-ru-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: tqk_<prefix>_<secret>\n  description: 'Project API key in the `tqk_<prefix>_<secret>` format — issued in the panel\n    app.tuqo.ru on the project''s “AI & API” tab (shown once). Passed in the `Authorization:\n    Bearer tqk_...` header. Permissions are set per key by section — create_sites, delete_sites\n    (true/false), code, content, leads, visitors, domains (none/view/edit), stats (none/view)\n    — and by site (all project sites or selected ones); pr'\n  sources:\n  - openapi/tuqo-ru-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tuqo-ru/authentication/tuqo-ru-authentication.yml
summary_line: http · 1 scheme
tags:
- Hosting
- Static Sites
- AI Integration
- Forms
- Deployment
---
