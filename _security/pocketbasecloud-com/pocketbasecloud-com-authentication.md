---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pocketbasecloud-com-openapi-generated.yml
  format: yaml
  label: PocketBase Cloud API
  slug: pocketbasecloud-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pocketbasecloud-com/openapi/_ae-authored/pocketbasecloud-com-openapi-generated.yml
auth_types: []
description: Authentication methods as described in PocketBase documentation.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PocketBase Cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: PocketBase Cloud declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PocketBase Cloud
provider_slug: pocketbasecloud-com
scheme_count: 2
schemes:
- evidence: A single client is considered authenticated as long as it sends valid Authorization:YOUR_AUTH_TOKEN header with the request.
  header: Authorization
  how_to_obtain: Obtain the JWT token via the auth collection APIs (e.g., authWithPassword, authWithOTP, authWithOAuth2).
  location: header
  name: Authorization header
  type: http-bearer
- evidence: You can also authenticate your users with an OAuth2 provider (Google, GitHub, Microsoft, etc.).
  how_to_obtain: Configure the provider in the PocketBase auth collection options with client ID and secret, then call authWithOAuth2 in the SDK.
  name: OAuth2 provider
  type: oauth2
slug: pocketbasecloud-com-authentication
source_filename: pocketbasecloud-com-authentication.yml
source_heading: Authentication Profile
source_url: https://pocketbase.io/docs/authentication/
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pocketbase.io/docs/authentication/\nsources:\n- https://pocketbase.io/docs/authentication/\n- https://pocketbasecloud.com/docs/pocketbase/user-authentication/\n- https://pocketbasecloud.com/docs/getting-started/quickstart/\n- https://pocketbasecloud.com/docs/getting-started/creating-a-project/\ndescription: Authentication methods as described in PocketBase documentation.\nschemes:\n- type: http-bearer\n  name: Authorization header\n  evidence: A single client is considered authenticated as long as it sends valid Authorization:YOUR_AUTH_TOKEN header with the request.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain the JWT token via the auth collection APIs (e.g., authWithPassword, authWithOTP, authWithOAuth2).\n- type: oauth2\n  name: OAuth2 provider\n  evidence: You can also authenticate your users with an OAuth2 provider (Google, GitHub, Microsoft,\
  \ etc.).\n  how_to_obtain: Configure the provider in the PocketBase auth collection options with client ID and secret, then call authWithOAuth2 in the SDK.\ndocs: https://pocketbase.io/docs/authentication/\n"
source_yaml_url: https://artifacts.apis.io/pocketbasecloud-com/authentication/pocketbasecloud-com-authentication.yml
summary_line: 2 schemes
tags:
- Hosting
- PocketBase
- Cloud
- Managed Service
---
