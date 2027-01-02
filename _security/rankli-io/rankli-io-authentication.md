---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rankli-io-openapi-generated.yml
  format: yaml
  label: Rankli API
  slug: rankli-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rankli-io/openapi/_ae-authored/rankli-io-openapi-generated.yml
auth_types: []
description: Authentication methods for Rankli integrations
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Rankli Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rankli declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Rankli
provider_slug: rankli-io
scheme_count: 3
schemes:
- evidence: Ghost’s Admin API takes a key that is two halves separated by a colon, an id and a secret, and we sign a short-lived token with it for every request.
  header: Authorization
  location: header
  name: Ghost Admin API token
  type: http-bearer
- evidence: The connection needs a server API key and the collection to write into; we can create a collection with the right shape for you.
  header: Authorization
  location: header
  name: Framer server API key
  type: http-bearer
- evidence: Reveal and copy the Admin API access token . It starts shpat_ and is shown once.
  header: Authorization
  location: header
  name: Shopify Admin API access token
  type: http-bearer
slug: rankli-io-authentication
source_filename: rankli-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.rankli.io/docs/ghost
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.rankli.io/docs/ghost\nsources:\n- https://www.rankli.io/docs/ghost\n- https://www.rankli.io/docs/framer\n- https://www.rankli.io/docs/shopify\n- https://www.rankli.io/docs/getting-started\ndescription: Authentication methods for Rankli integrations\nschemes:\n- type: http-bearer\n  name: Ghost Admin API token\n  evidence: Ghost’s Admin API takes a key that is two halves separated by a colon, an id and a secret, and we sign a short-lived token with it\n    for every request.\n  location: header\n  header: Authorization\n- type: http-bearer\n  name: Framer server API key\n  evidence: The connection needs a server API key and the collection to write into; we can create a collection with the right shape for you.\n  location: header\n  header: Authorization\n- type: http-bearer\n  name: Shopify Admin API access token\n  evidence: Reveal and copy the Admin API access token\
  \ . It starts shpat_ and is shown once.\n  location: header\n  header: Authorization\ndocs: https://www.rankli.io/docs/ghost\n"
source_yaml_url: https://artifacts.apis.io/rankli-io/authentication/rankli-io-authentication.yml
summary_line: 3 schemes
tags:
- Answer Engine Optimization
- Business Visibility
- AI Assistants
---
