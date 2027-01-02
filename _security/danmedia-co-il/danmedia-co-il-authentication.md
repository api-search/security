---
anonymous_access: false
api_key_in: []
api_specs:
- filename: danmedia-co-il-agency-api-openapi.yml
  format: yaml
  label: Dan Media Agency API
  slug: danmedia-co-il-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-agency-api-openapi.yml
- filename: danmedia-co-il-content-api-openapi.yml
  format: yaml
  label: Dan Media Content API
  slug: danmedia-co-il-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-content-api-openapi.yml
- filename: danmedia-co-il-inquiries-api-openapi.yml
  format: yaml
  label: Dan Media Inquiries API
  slug: danmedia-co-il-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-inquiries-api-openapi.yml
- filename: danmedia-co-il-jobs-api-openapi.yml
  format: yaml
  label: Dan Media Jobs API
  slug: danmedia-co-il-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-jobs-api-openapi.yml
- filename: danmedia-co-il-meta-api-openapi.yml
  format: yaml
  label: Dan Media Meta API
  slug: danmedia-co-il-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-meta-api-openapi.yml
- filename: danmedia-co-il-nlweb-api-openapi.yml
  format: yaml
  label: Dan Media NL Web API
  slug: danmedia-co-il-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-nlweb-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Dan Media Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Dan Media secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Dan Media
provider_slug: danmedia-co-il
scheme_count: 1
schemes:
- description: Optional. The API is public; a token only gives the client its own rate limit of 600 requests per 60 seconds. Register at POST https://danmedia.co.il/oauth/register (RFC 7591), then get a token with the client credentials grant.
  flows:
  - flow: clientCredentials
    scopes: 1
    tokenUrl: https://danmedia.co.il/oauth/token
  name: oauth2
  sources:
  - openapi/danmedia-co-il-openapi.json
  type: oauth2
slug: danmedia-co-il-authentication
source_filename: danmedia-co-il-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: derived\nsource: openapi/danmedia-co-il-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://danmedia.co.il/oauth/token\n    scopes: 1\n  description: Optional. The API is public; a token only gives the client its own rate limit\n    of 600 requests per 60 seconds. Register at POST https://danmedia.co.il/oauth/register (RFC\n    7591), then get a token with the client credentials grant.\n  sources:\n  - openapi/danmedia-co-il-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/danmedia-co-il/authentication/danmedia-co-il-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Shopify
- E-commerce
- Israel
- Agency
- Select Partner
---
