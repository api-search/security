---
anonymous_access: false
api_key_in: []
api_specs:
- filename: slides-com-account-api-openapi.yml
  format: yaml
  label: Slides Account API
  slug: slides-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-account-api-openapi.yml
- filename: slides-com-browse-decks-api-openapi.yml
  format: yaml
  label: Slides Browse decks API
  slug: slides-com-browse-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-browse-decks-api-openapi.yml
- filename: slides-com-exports-api-openapi.yml
  format: yaml
  label: Slides Exports API
  slug: slides-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-exports-api-openapi.yml
- filename: slides-com-manage-decks-api-openapi.yml
  format: yaml
  label: Slides Manage decks API
  slug: slides-com-manage-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-manage-decks-api-openapi.yml
- filename: slides-com-sharing-api-openapi.yml
  format: yaml
  label: Slides Sharing API
  slug: slides-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-sharing-api-openapi.yml
- filename: slides-com-slides-api-openapi.yml
  format: yaml
  label: Slides Slides API
  slug: slides-com-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-slides-api-openapi.yml
- filename: slides-com-team-api-openapi.yml
  format: yaml
  label: Slides Team API
  slug: slides-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-team-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Slides Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Slides secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Slides
provider_slug: slides-com
scheme_count: 2
schemes:
- description: Slides API key. Create and revoke keys at /users/api.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/slides-com-openapi.yml
  type: http
- description: Public clients use authorization code flow with S256 PKCE. The default resource is the REST API.
  flows:
  - authorizationUrl: https://slides.com/oauth/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://slides.com/oauth/token
  name: oauth2
  sources:
  - openapi/slides-com-openapi.yml
  type: oauth2
slug: slides-com-authentication
source_filename: slides-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/slides-com-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Slides API key. Create and revoke keys at /users/api.\n  sources:\n  - openapi/slides-com-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://slides.com/oauth/authorize\n    tokenUrl: https://slides.com/oauth/token\n    scopes: 2\n  description: Public clients use authorization code flow with S256 PKCE. The default resource\n    is the REST API.\n  sources:\n  - openapi/slides-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/slides-com/authentication/slides-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Presentation
- Collaboration
- Artificial Intelligence
- Software-as-a-Service
- Slides
---
