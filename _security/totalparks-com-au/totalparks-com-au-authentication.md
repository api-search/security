---
anonymous_access: false
api_key_in: []
api_specs:
- filename: totalparks-com-au-auth-api-openapi.yml
  format: yaml
  label: Total Parks Auth API
  slug: totalparks-com-au-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-auth-api-openapi.yml
- filename: totalparks-com-au-availability-api-openapi.yml
  format: yaml
  label: Total Parks Availability API
  slug: totalparks-com-au-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-availability-api-openapi.yml
- filename: totalparks-com-au-bookings-api-openapi.yml
  format: yaml
  label: Total Parks Bookings API
  slug: totalparks-com-au-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-bookings-api-openapi.yml
- filename: totalparks-com-au-carts-api-openapi.yml
  format: yaml
  label: Total Parks Carts API
  slug: totalparks-com-au-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-carts-api-openapi.yml
- filename: totalparks-com-au-embed-integrators-api-openapi.yml
  format: yaml
  label: Total Parks Embed Integrators API
  slug: totalparks-com-au-embed-integrators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-embed-integrators-api-openapi.yml
- filename: totalparks-com-au-health-api-openapi.yml
  format: yaml
  label: Total Parks Health API
  slug: totalparks-com-au-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-health-api-openapi.yml
- filename: totalparks-com-au-oauth-api-openapi.yml
  format: yaml
  label: Total Parks OAuth API
  slug: totalparks-com-au-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-oauth-api-openapi.yml
- filename: totalparks-com-au-park-claim-requests-api-openapi.yml
  format: yaml
  label: Total Parks Park Claim Requests API
  slug: totalparks-com-au-park-claim-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-park-claim-requests-api-openapi.yml
- filename: totalparks-com-au-property-features-api-openapi.yml
  format: yaml
  label: Total Parks Property Features API
  slug: totalparks-com-au-property-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-property-features-api-openapi.yml
- filename: totalparks-com-au-property-highlights-api-openapi.yml
  format: yaml
  label: Total Parks Property Highlights API
  slug: totalparks-com-au-property-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-property-highlights-api-openapi.yml
- filename: totalparks-com-au-property-images-api-openapi.yml
  format: yaml
  label: Total Parks Property Images API
  slug: totalparks-com-au-property-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-property-images-api-openapi.yml
- filename: totalparks-com-au-property-managements-api-openapi.yml
  format: yaml
  label: Total Parks Property Managements API
  slug: totalparks-com-au-property-managements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-property-managements-api-openapi.yml
- filename: totalparks-com-au-propertys-api-openapi.yml
  format: yaml
  label: Total Parks Propertys API
  slug: totalparks-com-au-propertys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-propertys-api-openapi.yml
- filename: totalparks-com-au-tokens-api-openapi.yml
  format: yaml
  label: Total Parks Tokens API
  slug: totalparks-com-au-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-tokens-api-openapi.yml
- filename: totalparks-com-au-trips-api-openapi.yml
  format: yaml
  label: Total Parks Trips API
  slug: totalparks-com-au-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-trips-api-openapi.yml
- filename: totalparks-com-au-well-known-api-openapi.yml
  format: yaml
  label: Total Parks .well Known API
  slug: totalparks-com-au-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/totalparks-com-au/openapi/totalparks-com-au-well-known-api-openapi.yml
auth_types: []
description: Authentication methods for Total Parks API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Total Parks Authentication
name_suffix: Authentication
oauth_flows: []
overview: Total Parks declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Total Parks
provider_slug: totalparks-com-au
scheme_count: 2
schemes:
- evidence: 'Send it as Authorization: Bearer tp_pat_… .'
  header: Authorization
  how_to_obtain: Create a personal access token in the account token page after signing in.
  location: header
  name: Personal Access Token
  type: http-bearer
- evidence: 'OAuth is published as RFC 8414 authorization-server metadata on the API host: https://api.totalparks.com.au/.well-known/oauth-authorization-server .'
  how_to_obtain: Refer to the OAuth metadata document for token and authorization endpoints.
  name: OAuth
  type: oauth2
slug: totalparks-com-au-authentication
source_filename: totalparks-com-au-authentication.yml
source_heading: Authentication Profile
source_url: https://totalparks.com.au/docs/auth
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://totalparks.com.au/docs/auth\nsources:\n- https://totalparks.com.au/docs/auth\n- https://totalparks.com.au/login?next=/account/tokens\ndescription: Authentication methods for Total Parks API\nschemes:\n- type: http-bearer\n  name: Personal Access Token\n  evidence: 'Send it as Authorization: Bearer tp_pat_… .'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a personal access token in the account token page after signing in.\n- type: oauth2\n  name: OAuth\n  evidence: 'OAuth is published as RFC 8414 authorization-server metadata on the API host: https://api.totalparks.com.au/.well-known/oauth-authorization-server\n    .'\n  how_to_obtain: Refer to the OAuth metadata document for token and authorization endpoints.\ndocs: https://totalparks.com.au/docs/auth\n"
source_yaml_url: https://artifacts.apis.io/totalparks-com-au/authentication/totalparks-com-au-authentication.yml
summary_line: 2 schemes
tags:
- Holiday Parks
- Caravan Parks
- Pet Friendly
---
