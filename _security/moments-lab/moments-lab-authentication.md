---
anonymous_access: false
api_key_in: []
api_specs:
- filename: moments-lab-byos-credential-api-openapi.yml
  format: yaml
  label: Moments Lab BYOS Credential API
  slug: moments-lab-byos-credential-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-byos-credential-api-openapi.yml
- filename: moments-lab-event-api-openapi.yml
  format: yaml
  label: Moments Lab Event API
  slug: moments-lab-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-event-api-openapi.yml
- filename: moments-lab-just-index-api-openapi.yml
  format: yaml
  label: Moments Lab Just Index API
  slug: moments-lab-just-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-just-index-api-openapi.yml
- filename: moments-lab-live-recording-api-openapi.yml
  format: yaml
  label: Moments Lab Live recording API
  slug: moments-lab-live-recording-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-live-recording-api-openapi.yml
- filename: moments-lab-media-api-openapi.yml
  format: yaml
  label: Moments Lab Media API
  slug: moments-lab-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-media-api-openapi.yml
- filename: moments-lab-mediahub-api-openapi.yml
  format: yaml
  label: Moments Lab Media Hub API
  slug: moments-lab-mediahub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-mediahub-api-openapi.yml
- filename: moments-lab-mediametadata-api-openapi.yml
  format: yaml
  label: Moments Lab Media Metadata API
  slug: moments-lab-mediametadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-mediametadata-api-openapi.yml
- filename: moments-lab-organisation-api-openapi.yml
  format: yaml
  label: Moments Lab Organisation API
  slug: moments-lab-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-organisation-api-openapi.yml
- filename: moments-lab-program-api-openapi.yml
  format: yaml
  label: Moments Lab Program API
  slug: moments-lab-program-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moments-lab/openapi/moments-lab-program-api-openapi.yml
auth_types:
- http
- openIdConnect
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Moments Lab Authentication
name_suffix: Authentication
oauth_flows: []
overview: Moments Lab secures its APIs with http and openIdConnect across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Moments Lab
provider_slug: moments-lab
scheme_count: 2
schemes:
- name: Api-token
  scheme: bearer
  sources:
  - openapi/moments-lab-openapi.yml
  type: http
- name: openId
  openIdConnectUrl: https://newsbridge.eu.auth0.com/.well-known/openid-configuration
  sources:
  - openapi/moments-lab-openapi.yml
  type: openIdConnect
slug: moments-lab-authentication
source_filename: moments-lab-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/moments-lab-openapi.yml\nsummary:\n  types:\n  - http\n  - openIdConnect\nschemes:\n- name: Api-token\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/moments-lab-openapi.yml\n- name: openId\n  type: openIdConnect\n  openIdConnectUrl: https://newsbridge.eu.auth0.com/.well-known/openid-configuration\n  sources:\n  - openapi/moments-lab-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/moments-lab/authentication/moments-lab-authentication.yml
summary_line: http/openIdConnect · 2 schemes
tags:
- Company
- Artificial Intelligence
- Video
- Media
- Video Indexing
- Content Discovery
- Search
---
