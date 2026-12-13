---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postbase-so-account-api-openapi.yml
  format: yaml
  label: Berkway Group Limited Account API
  slug: postbase-so-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbase-so/openapi/postbase-so-account-api-openapi.yml
- filename: postbase-so-analytics-api-openapi.yml
  format: yaml
  label: Berkway Group Limited Analytics API
  slug: postbase-so-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbase-so/openapi/postbase-so-analytics-api-openapi.yml
- filename: postbase-so-channels-api-openapi.yml
  format: yaml
  label: Berkway Group Limited Channels API
  slug: postbase-so-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbase-so/openapi/postbase-so-channels-api-openapi.yml
- filename: postbase-so-media-api-openapi.yml
  format: yaml
  label: Berkway Group Limited Media API
  slug: postbase-so-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbase-so/openapi/postbase-so-media-api-openapi.yml
- filename: postbase-so-posts-api-openapi.yml
  format: yaml
  label: Berkway Group Limited Posts API
  slug: postbase-so-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbase-so/openapi/postbase-so-posts-api-openapi.yml
- filename: postbase-so-webhooks-api-openapi.yml
  format: yaml
  label: Berkway Group Limited Webhooks API
  slug: postbase-so-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbase-so/openapi/postbase-so-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for Postbase API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Berkway Group Limited Authentication
name_suffix: Authentication
oauth_flows: []
overview: Berkway Group Limited declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Berkway Group Limited
provider_slug: postbase-so
scheme_count: 1
schemes:
- evidence: The Postbase REST API is authenticated with an API key . Generate one under AI & API in the app, then send it as a bearer token.
  header: Authorization
  how_to_obtain: Generate an API key under AI & API in the Postbase app.
  location: header
  name: Bearer
  type: http-bearer
slug: postbase-so-authentication
source_filename: postbase-so-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.postbase.so/api/authentication
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.postbase.so/api/authentication\nsources:\n- https://docs.postbase.so/api/authentication\ndescription: Authentication schemes for Postbase API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: The Postbase REST API is authenticated with an API key . Generate one under AI & API in the app, then send it as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key under AI & API in the Postbase app.\ndocs: https://docs.postbase.so/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/postbase-so/authentication/postbase-so-authentication.yml
summary_line: 1 scheme
tags:
- Social Media
- Scheduler
- AI Agents
- Open Source
---
