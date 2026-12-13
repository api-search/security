---
anonymous_access: false
api_key_in: []
api_specs:
- filename: farcaster-casts-api-openapi.yml
  format: yaml
  label: Farcaster Casts API
  slug: farcaster-casts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-casts-api-openapi.yml
- filename: farcaster-events-api-openapi.yml
  format: yaml
  label: Farcaster Events API
  slug: farcaster-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-events-api-openapi.yml
- filename: farcaster-info-api-openapi.yml
  format: yaml
  label: Farcaster Info API
  slug: farcaster-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-info-api-openapi.yml
- filename: farcaster-links-api-openapi.yml
  format: yaml
  label: Farcaster Links API
  slug: farcaster-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-links-api-openapi.yml
- filename: farcaster-reactions-api-openapi.yml
  format: yaml
  label: Farcaster Reactions API
  slug: farcaster-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-reactions-api-openapi.yml
- filename: farcaster-submit-api-openapi.yml
  format: yaml
  label: Farcaster Submit API
  slug: farcaster-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-submit-api-openapi.yml
- filename: farcaster-verifications-api-openapi.yml
  format: yaml
  label: Farcaster Verifications API
  slug: farcaster-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-verifications-api-openapi.yml
- filename: farcaster-on-chain-api-openapi.yml
  format: yaml
  label: Farcaster On Chain API
  slug: farcaster-on-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-on-chain-api-openapi.yml
- filename: farcaster-user-data-api-openapi.yml
  format: yaml
  label: Farcaster User Data API
  slug: farcaster-user-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farcaster/openapi/farcaster-user-data-api-openapi.yml
auth_types: []
description: Authentication schemes for Farcaster Mini Apps
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Farcaster Authentication
name_suffix: Authentication
oauth_flows: []
overview: Farcaster declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Farcaster
provider_slug: farcaster
scheme_count: 1
schemes:
- evidence: Quick Auth uses Sign in with Farcaster under the hood to authenticate the user and returns a standard JWT that can be easily verified by your server and used as a session token.
  header: Authorization
  how_to_obtain: Obtain a JWT by performing Quick Auth, which internally uses Sign in with Farcaster to generate a signed credential and returns a JWT.
  location: header
  name: Quick Auth JWT
  type: http-bearer
slug: farcaster-authentication
source_filename: farcaster-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.neynar.com/docs/mini-app-authentication
source_yaml: "generated: '2026-12-08'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.neynar.com/docs/mini-app-authentication\nsources:\n- https://docs.neynar.com/docs/mini-app-authentication\n- https://docs.neynar.com/miniapps/blog/oauth\n- https://github.com/farcasterxyz/protocol/discussions/231\n- https://miniapps.farcaster.xyz/docs/guides/auth\ndescription: Authentication schemes for Farcaster Mini Apps\nschemes:\n- type: http-bearer\n  name: Quick Auth JWT\n  evidence: Quick Auth uses Sign in with Farcaster under the hood to authenticate the user and returns a standard JWT that can be easily verified\n    by your server and used as a session token.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a JWT by performing Quick Auth, which internally uses Sign in with Farcaster to generate a signed credential and returns\n    a JWT.\ndocs: https://docs.neynar.com/docs/mini-app-authentication\n"
source_yaml_url: https://artifacts.apis.io/farcaster/authentication/farcaster-authentication.yml
summary_line: 1 scheme
tags:
- Farcaster
- Social
- Decentralized
- Protocol
- Mini Apps
- Frames
- Authentication
- Web3
- SDK
---
