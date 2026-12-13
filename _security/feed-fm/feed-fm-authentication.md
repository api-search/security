---
anonymous_access: false
api_key_in: []
api_specs:
- filename: feed-fm-v3-openapi.yml
  format: yaml
  label: Feed Radio API (v3) API
  slug: feed-radio-api-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feed-fm/openapi/_original/feed-fm-v3-openapi.yml
auth_types: []
description: Authentication uses HTTP Basic authentication where the Feed.fm token is the username and the secret is the password.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Feed.fm Authentication
name_suffix: Authentication
oauth_flows: []
overview: Feed.fm declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Feed.fm
provider_slug: feed-fm
scheme_count: 1
schemes:
- evidence: HTTP Basic authentication, with the token as the username and the secret as the password.
  header: Authorization
  how_to_obtain: The token and secret are provided in the Customer Portal as the app’s consumer credentials, or can be minted as short‑lived access credentials via POST https://feed.fm/api/v3/access_token using the consumer credentials.
  location: header
  name: Basic
  type: http-basic
slug: feed-fm-authentication
source_filename: feed-fm-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.feed.fm/docs/Apps-and-Credentials/
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.feed.fm/docs/Apps-and-Credentials/\nsources:\n- https://docs.feed.fm/docs/Apps-and-Credentials/\n- https://docs.feed.fm/docs/Apps-and-Credentials/\n- https://docs.feed.fm/docs/Welcome/\n- https://docs.feed.fm/docs/API/Credentials/\ndescription: Authentication uses HTTP Basic authentication where the Feed.fm token is the username and the secret is the password.\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: HTTP Basic authentication, with the token as the username and the secret as the password.\n  location: header\n  header: Authorization\n  how_to_obtain: The token and secret are provided in the Customer Portal as the app’s consumer credentials, or can be minted as short‑lived access\n    credentials via POST https://feed.fm/api/v3/access_token using the consumer credentials.\ndocs: https://docs.feed.fm/docs/Apps-and-Credentials/\n"
source_yaml_url: https://artifacts.apis.io/feed-fm/authentication/feed-fm-authentication.yml
summary_line: 1 scheme
tags:
- Music
- SDK
- Licensing
- Wellness
---
