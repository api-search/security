---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thommidhi-com-briefs-api-openapi.yml
  format: yaml
  label: Thommidhi Briefs API
  slug: thommidhi-com-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-briefs-api-openapi.yml
- filename: thommidhi-com-deals-api-openapi.yml
  format: yaml
  label: Thommidhi Deals API
  slug: thommidhi-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-deals-api-openapi.yml
- filename: thommidhi-com-offers-api-openapi.yml
  format: yaml
  label: Thommidhi Offers API
  slug: thommidhi-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-offers-api-openapi.yml
- filename: thommidhi-com-plans-api-openapi.yml
  format: yaml
  label: Thommidhi Plans API
  slug: thommidhi-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-plans-api-openapi.yml
- filename: thommidhi-com-profile-api-openapi.yml
  format: yaml
  label: Thommidhi Profile API
  slug: thommidhi-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-profile-api-openapi.yml
- filename: thommidhi-com-terms-api-openapi.yml
  format: yaml
  label: Thommidhi Terms API
  slug: thommidhi-com-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-terms-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Thommidhi Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Thommidhi secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Thommidhi
provider_slug: thommidhi-com
scheme_count: 2
schemes:
- description: A personal access key (oli_sk_…) made in your Lab, or an OAuth access token.
  name: bearer
  scheme: bearer
  sources:
  - openapi/thommidhi-com-openapi.json
  type: http
- description: PKCE (S256) required. Access tokens last 60 minutes; refresh tokens rotate.
  flows:
  - authorizationUrl: https://thommidhi.com/oauth/authorize
    flow: authorizationCode
    scopes: 6
    tokenUrl: https://thommidhi.com/oauth/token
  name: oauth
  sources:
  - openapi/thommidhi-com-openapi.json
  type: oauth2
slug: thommidhi-com-authentication
source_filename: thommidhi-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/thommidhi-com-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A personal access key (oli_sk_…) made in your Lab, or an OAuth access token.\n  sources:\n  - openapi/thommidhi-com-openapi.json\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://thommidhi.com/oauth/authorize\n    tokenUrl: https://thommidhi.com/oauth/token\n    scopes: 6\n  description: PKCE (S256) required. Access tokens last 60 minutes; refresh tokens rotate.\n  sources:\n  - openapi/thommidhi-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/thommidhi-com/authentication/thommidhi-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Creator Marketing
- Influencer Discovery
- Indian Languages
- Brand Engagement
- Free for Brands
---
