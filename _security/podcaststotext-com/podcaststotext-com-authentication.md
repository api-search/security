---
anonymous_access: false
api_key_in: []
api_specs:
- filename: podcaststotext-com-episodes-api-openapi.yml
  format: yaml
  label: Podcast to Text Episodes API
  slug: podcaststotext-com-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-episodes-api-openapi.yml
- filename: podcaststotext-com-podcasts-api-openapi.yml
  format: yaml
  label: Podcast to Text Podcasts API
  slug: podcaststotext-com-podcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-podcasts-api-openapi.yml
- filename: podcaststotext-com-shows-api-openapi.yml
  format: yaml
  label: Podcast to Text Shows API
  slug: podcaststotext-com-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-shows-api-openapi.yml
- filename: podcaststotext-com-transcriptions-api-openapi.yml
  format: yaml
  label: Podcast to Text Transcriptions API
  slug: podcaststotext-com-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-transcriptions-api-openapi.yml
- filename: podcaststotext-com-uploads-api-openapi.yml
  format: yaml
  label: Podcast to Text Uploads API
  slug: podcaststotext-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-uploads-api-openapi.yml
- filename: podcaststotext-com-usage-api-openapi.yml
  format: yaml
  label: Podcast to Text Usage API
  slug: podcaststotext-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-usage-api-openapi.yml
- filename: podcaststotext-com-webhooks-api-openapi.yml
  format: yaml
  label: Podcast to Text Webhooks API
  slug: podcaststotext-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podcaststotext-com/openapi/podcaststotext-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for PodcastsToText API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Podcast to Text Authentication
name_suffix: Authentication
oauth_flows: []
overview: Podcast to Text declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Podcast to Text
provider_slug: podcaststotext-com
scheme_count: 2
schemes:
- evidence: Every request carries an API key as a bearer token.
  header: Authorization
  how_to_obtain: Keys are created, scoped and revoked from the dashboard; the raw key is shown once at creation.
  location: header
  name: Authorization
  scopes:
  - transcriptions:read
  - transcriptions:write
  - shows:read
  - shows:write
  - ai:write
  type: http-bearer
- evidence: 'or, if a bearer header is awkward in your client curl https://podcaststotext.com/api/v1/usage \ -H "X-API-Key: ptt_a3f9c1e2b7d4…"'
  header: X-API-Key
  how_to_obtain: Keys are created, scoped and revoked from the dashboard; the raw key is shown once at creation.
  location: header
  name: X-API-Key
  scopes:
  - transcriptions:read
  - transcriptions:write
  - shows:read
  - shows:write
  - ai:write
  type: apiKey
slug: podcaststotext-com-authentication
source_filename: podcaststotext-com-authentication.yml
source_heading: Authentication Profile
source_url: https://podcaststotext.com/docs/authentication
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://podcaststotext.com/docs/authentication\nsources:\n- https://podcaststotext.com/docs/authentication\n- https://podcaststotext.com/docs/quickstart\n- https://podcaststotext.com/docs/webhooks\ndescription: Authentication schemes for PodcastsToText API\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: Every request carries an API key as a bearer token.\n  location: header\n  header: Authorization\n  scopes:\n  - transcriptions:read\n  - transcriptions:write\n  - shows:read\n  - shows:write\n  - ai:write\n  how_to_obtain: Keys are created, scoped and revoked from the dashboard; the raw key is shown once at creation.\n- type: apiKey\n  name: X-API-Key\n  evidence: 'or, if a bearer header is awkward in your client curl https://podcaststotext.com/api/v1/usage \\ -H \"X-API-Key: ptt_a3f9c1e2b7d4…\"'\n  location: header\n  header: X-API-Key\n  scopes:\n  - transcriptions:read\n\
  \  - transcriptions:write\n  - shows:read\n  - shows:write\n  - ai:write\n  how_to_obtain: Keys are created, scoped and revoked from the dashboard; the raw key is shown once at creation.\nnote: There is no OAuth flow for this API.\ndocs: https://podcaststotext.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/podcaststotext-com/authentication/podcaststotext-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Podcasts
- Transcription
- Artificial Intelligence
- Audio
---
