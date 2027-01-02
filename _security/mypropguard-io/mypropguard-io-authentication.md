---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mypropguard-io-datasets-api-openapi.yml
  format: yaml
  label: MyPropEdge Datasets API
  slug: mypropguard-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mypropguard-io/openapi/mypropguard-io-datasets-api-openapi.yml
auth_types: []
description: Authentication methods for MyPropEdge as described on the pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MyPropEdge Authentication
name_suffix: Authentication
oauth_flows: []
overview: MyPropEdge declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MyPropEdge
provider_slug: mypropguard-io
scheme_count: 2
schemes:
- evidence: '"Authorization: Bearer mpe_YOUR_KEY"'
  header: Authorization
  how_to_obtain: Create a key in Settings and use it as a Bearer token.
  location: header
  name: MyPropEdge API Key
  type: http-bearer
- evidence: Sign in with MyPropEdge and press Allow.
  how_to_obtain: Sign in with MyPropEdge and press Allow.
  name: MyPropEdge OAuth
  type: oauth2
slug: mypropguard-io-authentication
source_filename: mypropguard-io-authentication.yml
source_heading: Authentication Profile
source_url: https://edge.mypropguard.io/ai
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://edge.mypropguard.io/ai\nsources:\n- https://edge.mypropguard.io/ai\n- https://edge.mypropguard.io/ai.md\ndescription: Authentication methods for MyPropEdge as described on the pages.\nschemes:\n- type: http-bearer\n  name: MyPropEdge API Key\n  evidence: '\"Authorization: Bearer mpe_YOUR_KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings and use it as a Bearer token.\n- type: oauth2\n  name: MyPropEdge OAuth\n  evidence: Sign in with MyPropEdge and press Allow.\n  how_to_obtain: Sign in with MyPropEdge and press Allow.\ndocs: https://edge.mypropguard.io/ai\n"
source_yaml_url: https://artifacts.apis.io/mypropguard-io/authentication/mypropguard-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Finance
- Prop Firm
- Research
- Artificial Intelligence
- Trading
---
