---
anonymous_access: false
api_key_in: []
api_specs:
- filename: koddi-ad-groups-api-openapi.yml
  format: yaml
  label: Koddi Ad Groups API
  slug: koddi-ad-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-ad-groups-api-openapi.yml
- filename: koddi-auction-engine-api-openapi.yml
  format: yaml
  label: Koddi Auction Engine API
  slug: koddi-auction-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-auction-engine-api-openapi.yml
- filename: koddi-creative-associations-api-openapi.yml
  format: yaml
  label: Koddi Creative Associations API
  slug: koddi-creative-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-creative-associations-api-openapi.yml
- filename: koddi-creatives-api-openapi.yml
  format: yaml
  label: Koddi Creatives API
  slug: koddi-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-creatives-api-openapi.yml
- filename: koddi-event-collection-api-openapi.yml
  format: yaml
  label: Koddi Event Collection API
  slug: koddi-event-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-event-collection-api-openapi.yml
- filename: koddi-events-api-openapi.yml
  format: yaml
  label: Koddi Events API
  slug: koddi-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-events-api-openapi.yml
- filename: koddi-funds-api-openapi.yml
  format: yaml
  label: Koddi Funds API
  slug: koddi-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-funds-api-openapi.yml
- filename: koddi-member-groups-api-openapi.yml
  format: yaml
  label: Koddi Member Groups API
  slug: koddi-member-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-member-groups-api-openapi.yml
- filename: koddi-report-api-openapi.yml
  format: yaml
  label: Koddi Report API
  slug: koddi-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-report-api-openapi.yml
- filename: koddi-session-api-openapi.yml
  format: yaml
  label: Koddi Session API
  slug: koddi-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-session-api-openapi.yml
- filename: koddi-targetings-api-openapi.yml
  format: yaml
  label: Koddi Targetings API
  slug: koddi-targetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koddi/openapi/koddi-targetings-api-openapi.yml
auth_types: []
description: Authentication uses a JWT id token returned by the login endpoint and sent in the Authorization header as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Koddi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Koddi declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Koddi
provider_slug: koddi
scheme_count: 1
schemes:
- evidence: The JWT id token. This will be used in all Authorization headers for subsequent requests.
  header: Authorization
  how_to_obtain: POST https://developers.koddi.com/reference/session-token-v1 (or /session-token-uat-v1) with body parameters `email` (string, required) and `password` (string, required) returns an `id_token` JWT.
  location: header
  name: Bearer token
  type: http-bearer
slug: koddi-authentication
source_filename: koddi-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.koddi.com/reference/session-token-v1
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.koddi.com/reference/session-token-v1\nsources:\n- https://developers.koddi.com/reference/session-token-v1\n- https://developers.koddi.com/reference/session-token-uat-v1\n- https://developers.koddi.com/docs/getting-started-with-koddi-ads/llms.txt\ndescription: Authentication uses a JWT id token returned by the login endpoint and sent in the Authorization header as a Bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: The JWT id token. This will be used in all Authorization headers for subsequent requests.\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://developers.koddi.com/reference/session-token-v1 (or /session-token-uat-v1) with body parameters `email` (string,\n    required) and `password` (string, required) returns an `id_token` JWT.\nnote: No OAuth2 flows, API keys, or other authentication mechanisms\
  \ are documented on the provided pages.\ndocs: https://developers.koddi.com/reference/session-token-v1\n"
source_yaml_url: https://artifacts.apis.io/koddi/authentication/koddi-authentication.yml
summary_line: 1 scheme
tags:
- Commerce Media
- Advertising
- Artificial Intelligence
- Retail
- Marketing
---
