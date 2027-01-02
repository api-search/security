---
anonymous_access: false
api_key_in: []
api_specs:
- filename: playbackhealth-authorize-api-openapi.yml
  format: yaml
  label: Playback Health Authorize API
  slug: playbackhealth-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playbackhealth/openapi/playbackhealth-authorize-api-openapi.yml
- filename: playbackhealth-notes-api-openapi.yml
  format: yaml
  label: Playback Health Notes API
  slug: playbackhealth-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playbackhealth/openapi/playbackhealth-notes-api-openapi.yml
- filename: playbackhealth-transcriptions-api-openapi.yml
  format: yaml
  label: Playback Health Transcriptions API
  slug: playbackhealth-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playbackhealth/openapi/playbackhealth-transcriptions-api-openapi.yml
auth_types: []
description: Authentication is performed by posting a clientId and secret to the /authorize endpoint to obtain a JWT idToken, which is then sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Playback Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Playback Health declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Playback Health
provider_slug: playbackhealth
scheme_count: 1
schemes:
- evidence: Request Authenticate a client using a client ID and secret to obtain an ID token.
  header: Authorization
  how_to_obtain: POST JSON body with clientId and secret to /authorize returns idToken JWT
  location: header
  name: BearerAuth
  type: http-bearer
slug: playbackhealth-authentication
source_filename: playbackhealth-authentication.yml
source_heading: Authentication Profile
source_url: https://apidocs.playbackhealth.com/openapi/paths/~1authorize/post
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://apidocs.playbackhealth.com/openapi/paths/~1authorize/post\nsources:\n- https://apidocs.playbackhealth.com/openapi/paths/~1authorize/post\ndescription: Authentication is performed by posting a clientId and secret to the /authorize endpoint to obtain a JWT idToken, which is then sent\n  as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: BearerAuth\n  evidence: Request Authenticate a client using a client ID and secret to obtain an ID token.\n  location: header\n  header: Authorization\n  how_to_obtain: POST JSON body with clientId and secret to /authorize returns idToken JWT\nnote: No OAuth2 flows, apiKey, or other schemes are documented.\ndocs: https://apidocs.playbackhealth.com/openapi/paths/~1authorize/post\n"
source_yaml_url: https://artifacts.apis.io/playbackhealth/authentication/playbackhealth-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Healthcare
- Clinical Documentation
- Ambient AI
- Transcription
- Patient Engagement
---
