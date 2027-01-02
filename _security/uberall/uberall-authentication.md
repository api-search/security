---
anonymous_access: false
api_key_in: []
api_specs:
- filename: uberall-openapi-generated.yml
  format: yaml
  label: Uberall API
  slug: uberall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uberall/openapi/_ae-authored/uberall-openapi-generated.yml
auth_types: []
description: Authentication uses API keys and bearer tokens passed in HTTP headers.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Uberall Authentication
name_suffix: Authentication
oauth_flows: []
overview: Uberall declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Uberall
provider_slug: uberall
scheme_count: 2
schemes:
- evidence: X-API-KEY – used for server-to-server communication. Not to be shared.
  header: X-API-KEY
  how_to_obtain: Retrieve the privateKey from your settings in the Uberall platform.
  location: header
  name: X-API-KEY
  type: apiKey
- evidence: X-PUBLIC-API-KEY – used for API calls made from the client’s browser. Limited rights, only usable for the status check.
  header: X-PUBLIC-API-KEY
  how_to_obtain: Retrieve the publicKey from your settings in the Uberall platform.
  location: header
  name: X-PUBLIC-API-KEY
  type: apiKey
slug: uberall-authentication
source_filename: uberall-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.uberall.com/guides/quickstart#authentication-and-versioning
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.uberall.com/guides/quickstart#authentication-and-versioning\nsources:\n- https://docs.uberall.com/guides/quickstart#authentication-and-versioning\n- https://docs.uberall.com/guides/quickstart.md\n- https://docs.uberall.com/guides/quickstart#content\n- https://docs.uberall.com/guides/quickstart\ndescription: Authentication uses API keys and bearer tokens passed in HTTP headers.\nschemes:\n- type: apiKey\n  name: X-API-KEY\n  evidence: X-API-KEY – used for server-to-server communication. Not to be shared.\n  location: header\n  header: X-API-KEY\n  how_to_obtain: Retrieve the privateKey from your settings in the Uberall platform.\n- type: apiKey\n  name: X-PUBLIC-API-KEY\n  evidence: X-PUBLIC-API-KEY – used for API calls made from the client’s browser. Limited rights, only usable for the status check.\n  location: header\n  header: X-PUBLIC-API-KEY\n  how_to_obtain: Retrieve\
  \ the publicKey from your settings in the Uberall platform.\ndocs: https://docs.uberall.com/guides/quickstart#authentication-and-versioning\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/uberall/authentication/uberall-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Marketing
- Artificial Intelligence
- Local SEO
- Listings
- Reviews
---
