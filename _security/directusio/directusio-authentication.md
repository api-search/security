---
anonymous_access: false
api_key_in: []
api_specs:
- filename: directusio-api-openapi-generated.yml
  format: yaml
  label: Directus api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/directusio/openapi/_ae-authored/directusio-api-openapi-generated.yml
- filename: directusio-core-openapi-generated.yml
  format: yaml
  label: Directus core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/directusio/openapi/_ae-authored/directusio-core-openapi-generated.yml
- filename: directusio-getting-started-openapi-generated.yml
  format: yaml
  label: Directus getting started API
  slug: getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/directusio/openapi/_ae-authored/directusio-getting-started-openapi-generated.yml
- filename: directusio-licensing-openapi-generated.yml
  format: yaml
  label: Directus licensing API
  slug: licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/directusio/openapi/_ae-authored/directusio-licensing-openapi-generated.yml
auth_types: []
description: Authentication methods for Directus API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Directus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Directus declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Directus
provider_slug: directusio
scheme_count: 3
schemes:
- evidence: 'Add the following header: Authorization: Bearer <token> .'
  header: Authorization
  how_to_obtain: Obtain a token via the Directus login endpoint (standard, session, or static token).
  location: header
  name: Authorization Header
  type: http-bearer
- evidence: 'Append the following query parameter: ?access_token=<token> .'
  how_to_obtain: Obtain a token via the Directus login endpoint (standard, session, or static token).
  location: query
  name: Query Parameter
  type: http-bearer
- evidence: The directus_session_token is used automatically.
  header: directus_session_token
  how_to_obtain: Obtain a session token via the Directus login endpoint with mode=session.
  location: cookie
  name: Session Cookie
  type: http-bearer
slug: directusio-authentication
source_filename: directusio-authentication.yml
source_heading: Authentication Profile
source_url: https://directus.com/docs/guides/connect/authentication
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://directus.com/docs/guides/connect/authentication\nsources:\n- https://directus.com/docs/guides/connect/authentication\n- https://directus.com/docs/guides/auth/tokens-cookies\n- https://directus.com/docs/guides/auth/access-control\n- https://directus.com/docs/configuration/auth-sso\ndescription: Authentication methods for Directus API\nschemes:\n- type: http-bearer\n  name: Authorization Header\n  evidence: 'Add the following header: Authorization: Bearer <token> .'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a token via the Directus login endpoint (standard, session, or static token).\n- type: http-bearer\n  name: Query Parameter\n  evidence: 'Append the following query parameter: ?access_token=<token> .'\n  location: query\n  how_to_obtain: Obtain a token via the Directus login endpoint (standard, session, or static token).\n- type: http-bearer\n\
  \  name: Session Cookie\n  evidence: The directus_session_token is used automatically.\n  location: cookie\n  header: directus_session_token\n  how_to_obtain: Obtain a session token via the Directus login endpoint with mode=session.\nnote: OAuth2 flows are not described on the provided pages; therefore they are omitted.\ndocs: https://directus.com/docs/guides/connect/authentication\n"
source_yaml_url: https://artifacts.apis.io/directusio/authentication/directusio-authentication.yml
summary_line: 3 schemes
tags:
- Company
- CMS
- Headless
- Open Source
---
