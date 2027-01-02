---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: google-places-places-api-openapi.yml
  format: yaml
  label: Google Places API
  slug: google-places-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-places/openapi/google-places-places-api-openapi.yml
- filename: google-places-search-api-openapi.yml
  format: yaml
  label: Google Places Search API
  slug: google-places-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-places/openapi/google-places-search-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Google Places Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Google Places secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Google Places
provider_slug: google-places
scheme_count: 3
schemes:
- description: Google Maps Platform API key passed in the X-Goog-Api-Key header.
  in: header
  name: ApiKeyAuth
  parameter: X-Goog-Api-Key
  sources:
  - openapi/openapi.yml
  type: apiKey
- description: Google Maps Platform API key passed as the key query parameter.
  in: query
  name: ApiKeyQuery
  parameter: key
  sources:
  - openapi/openapi.yml
  type: apiKey
- description: OAuth 2.0 bearer token authorization for the Google Maps Platform.
  flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/v2/auth
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://oauth2.googleapis.com/token
  name: OAuth2
  sources:
  - openapi/openapi.yml
  type: oauth2
slug: google-places-authentication
source_filename: google-places-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.google.com/maps/documentation/places/web-service/get-api-key\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  - query\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Goog-Api-Key\n  description: Google Maps Platform API key passed in the X-Goog-Api-Key header.\n  sources:\n  - openapi/openapi.yml\n- name: ApiKeyQuery\n  type: apiKey\n  in: query\n  parameter: key\n  description: Google Maps Platform API key passed as the key query parameter.\n  sources:\n  - openapi/openapi.yml\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/v2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n    scopes: 1\n  description: OAuth 2.0 bearer token authorization for the Google Maps Platform.\n  sources:\n  - openapi/openapi.yml\ndocs: https://developers.google.com/maps/documentation/places/web-service/get-api-key\n\
  derived_from: openapi/openapi.yml\ndocs_notes:\n- Google Maps Platform products are secured from unauthorized use by requiring API calls to include either an API key or OAuth\n  token.\n- Google strongly recommends restricting your API keys to enhance security by limiting usage to only necessary APIs for your\n  application.\n- 'OAuth: send Authorization: Bearer <token>; Pass the ID or name of your Google Cloud project that has billing enabled in\n  the X-Goog-User-Project header.'\nheader_requirements:\n- header: X-Goog-User-Project\n  when: OAuth token requests\n- header: X-Goog-FieldMask\n  when: Text Search, Nearby Search, Place Details (New)\n"
source_yaml_url: https://artifacts.apis.io/google-places/authentication/google-places-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Restaurant
- Geolocation
- Google
- Location
- Maps
- Places
- Points of Interest
---
