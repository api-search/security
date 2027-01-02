---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vistarmedia-bidders-api-openapi.yml
  format: yaml
  label: Vistar Media Bidders API
  slug: vistarmedia-bidders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-bidders-api-openapi.yml
- filename: vistarmedia-campaigns-api-openapi.yml
  format: yaml
  label: Vistar Media Campaigns API
  slug: vistarmedia-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-campaigns-api-openapi.yml
- filename: vistarmedia-creative-instances-api-openapi.yml
  format: yaml
  label: Vistar Media Creative Instances API
  slug: vistarmedia-creative-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-creative-instances-api-openapi.yml
- filename: vistarmedia-flex-creatives-api-openapi.yml
  format: yaml
  label: Vistar Media Flex Creatives API
  slug: vistarmedia-flex-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-flex-creatives-api-openapi.yml
- filename: vistarmedia-insertion-orders-api-openapi.yml
  format: yaml
  label: Vistar Media Insertion Orders API
  slug: vistarmedia-insertion-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-insertion-orders-api-openapi.yml
- filename: vistarmedia-line-items-api-openapi.yml
  format: yaml
  label: Vistar Media Line Items API
  slug: vistarmedia-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-line-items-api-openapi.yml
- filename: vistarmedia-orders-api-openapi.yml
  format: yaml
  label: Vistar Media Orders API
  slug: vistarmedia-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-orders-api-openapi.yml
- filename: vistarmedia-publishers-api-openapi.yml
  format: yaml
  label: Vistar Media Publishers API
  slug: vistarmedia-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-publishers-api-openapi.yml
- filename: vistarmedia-seats-api-openapi.yml
  format: yaml
  label: Vistar Media Seats API
  slug: vistarmedia-seats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-seats-api-openapi.yml
- filename: vistarmedia-targeting-api-openapi.yml
  format: yaml
  label: Vistar Media Targeting API
  slug: vistarmedia-targeting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-targeting-api-openapi.yml
- filename: vistarmedia-venues-api-openapi.yml
  format: yaml
  label: Vistar Media Venues API
  slug: vistarmedia-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-venues-api-openapi.yml
- filename: vistarmedia-advertisers-api-openapi.yml
  format: yaml
  label: Vistar Media Advertisers API
  slug: vistarmedia-advertisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-advertisers-api-openapi.yml
- filename: vistarmedia-creatives-api-openapi.yml
  format: yaml
  label: Vistar Media Creatives API
  slug: vistarmedia-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-creatives-api-openapi.yml
- filename: vistarmedia-networks-api-openapi.yml
  format: yaml
  label: Vistar Media Networks API
  slug: vistarmedia-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-networks-api-openapi.yml
auth_types: []
description: Vistar’s APIs use session-based authentication. To start an authenticated session, call the session endpoint using your API user’s login credentials (username and password). The API returns a Set‑Cookie header containing your session token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vistar Media Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vistar Media declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vistar Media
provider_slug: vistarmedia
scheme_count: 1
schemes:
- evidence: Vistar’s APIs use session-based authentication. To start an authenticated session, call the session endpoint using your API user’s login credentials (username and password). The API returns a Set‑Cookie header containing your session token.
  header: Cookie
  how_to_obtain: Create a dedicated API user with the API Access role, then POST the user's email and password to https://platform-api.vistarmedia.com/api/session to receive a Set‑Cookie header containing the session token.
  location: header
  name: session cookie
  type: other
slug: vistarmedia-authentication
source_filename: vistarmedia-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.vistarmedia.com/apis/setup-and-authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.vistarmedia.com/apis/setup-and-authentication.md\nsources:\n- https://developers.vistarmedia.com/apis/setup-and-authentication.md\n- https://developers.vistarmedia.com/apis/setup-and-authentication\n- https://developers.vistarmedia.com/\ndescription: Vistar’s APIs use session-based authentication. To start an authenticated session, call the session endpoint using your API user’s\n  login credentials (username and password). The API returns a Set‑Cookie header containing your session token.\nschemes:\n- type: other\n  name: session cookie\n  evidence: Vistar’s APIs use session-based authentication. To start an authenticated session, call the session endpoint using your API user’s\n    login credentials (username and password). The API returns a Set‑Cookie header containing your session token.\n  location: header\n  header: Cookie\n  how_to_obtain: Create a dedicated\
  \ API user with the API Access role, then POST the user's email and password to https://platform-api.vistarmedia.com/api/session\n    to receive a Set‑Cookie header containing the session token.\nnote: No OAuth2, API key, HTTP basic, or other standard schemes are documented.\ndocs: https://developers.vistarmedia.com/apis/setup-and-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/vistarmedia/authentication/vistarmedia-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Advertising
- Out-of-Home Advertising
- Digital Out Of Home
- Programmatic Advertising
- DSP
- Supply Side Platform
- AdTech
---
