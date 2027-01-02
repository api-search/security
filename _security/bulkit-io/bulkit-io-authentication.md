---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bulkit-io-channels-api-openapi.yml
  format: yaml
  label: Bulkit Channels API
  slug: bulkit-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-channels-api-openapi.yml
- filename: bulkit-io-media-api-openapi.yml
  format: yaml
  label: Bulkit Media API
  slug: bulkit-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-media-api-openapi.yml
- filename: bulkit-io-platforms-api-openapi.yml
  format: yaml
  label: Bulkit Platforms API
  slug: bulkit-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-platforms-api-openapi.yml
- filename: bulkit-io-posts-api-openapi.yml
  format: yaml
  label: Bulkit Posts API
  slug: bulkit-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-posts-api-openapi.yml
- filename: bulkit-io-stats-api-openapi.yml
  format: yaml
  label: Bulkit Stats API
  slug: bulkit-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-stats-api-openapi.yml
- filename: bulkit-io-tags-api-openapi.yml
  format: yaml
  label: Bulkit Tags API
  slug: bulkit-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-tags-api-openapi.yml
- filename: bulkit-io-usage-api-openapi.yml
  format: yaml
  label: Bulkit Usage API
  slug: bulkit-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-usage-api-openapi.yml
- filename: bulkit-io-webhooks-api-openapi.yml
  format: yaml
  label: Bulkit Webhooks API
  slug: bulkit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-webhooks-api-openapi.yml
auth_types: []
description: 'Bulkit supports two authentication methods: API keys and OAuth 2.1 with PKCE.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Bulkit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bulkit declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Bulkit
provider_slug: bulkit-io
scheme_count: 2
schemes:
- evidence: 'Send them as a Bearer token: `Authorization: Bearer bk_live_...`'
  header: Authorization
  how_to_obtain: 'Create keys in the dashboard: https://app.bulkit.io'
  location: header
  name: Bearer API key
  type: http-bearer
- evidence: 'Send the key in one of these two headers. They work the same way. x-api-key : bk_live_xxxxxxxxxxxxxxxx'
  header: x-api-key
  how_to_obtain: 'Create keys in the dashboard: https://app.bulkit.io'
  location: header
  name: x-api-key header
  type: apiKey
slug: bulkit-io-authentication
source_filename: bulkit-io-authentication.yml
source_heading: Authentication Profile
source_url: https://bulkit.io/auth.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://bulkit.io/auth.md\nsources:\n- https://bulkit.io/auth.md\n- https://docs.bulkit.io/docs/api-keys\n- https://docs.bulkit.io/docs/apps/x\n- https://docs.bulkit.io/docs/apps/youtube\ndescription: 'Bulkit supports two authentication methods: API keys and OAuth 2.1 with PKCE.'\nschemes:\n- type: http-bearer\n  name: Bearer API key\n  evidence: 'Send them as a Bearer token: `Authorization: Bearer bk_live_...`'\n  location: header\n  header: Authorization\n  how_to_obtain: 'Create keys in the dashboard: https://app.bulkit.io'\n- type: apiKey\n  name: x-api-key header\n  evidence: 'Send the key in one of these two headers. They work the same way. x-api-key : bk_live_xxxxxxxxxxxxxxxx'\n  location: header\n  header: x-api-key\n  how_to_obtain: 'Create keys in the dashboard: https://app.bulkit.io'\ndocs: https://bulkit.io/auth.md\nnote: 1 extracted row(s) were dropped because their\
  \ quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/bulkit-io/authentication/bulkit-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Social Media
- Marketing
- Automation
---
