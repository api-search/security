---
anonymous_access: false
api_key_in: []
api_specs:
- filename: maproll-io-openapi-generated.yml
  format: yaml
  label: maproll Map API
  slug: maproll-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maproll-io/openapi/_ae-authored/maproll-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: maproll Authentication
name_suffix: Authentication
oauth_flows: []
overview: maproll declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: maproll
provider_slug: maproll-io
scheme_count: 3
schemes:
- header: 'Authorization: Bearer mr_live_…'
  optional: true
  scheme: bearer
  type: http
- in: header
  name: X-Api-Key
  optional: true
  type: apiKey
- description: The MCP server appends k (the key payload, without the secret) and t (an HMAC over that exact URL's parameters); the API verifies both with no database lookup. The token is bound to one map.
  docs: https://docs.maproll.io/docs/mcp/install/
  type: signed-url
slug: maproll-io-authentication
source_filename: maproll-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: maproll authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.maproll.io/docs/getting-started/authentication/\ndocs: https://docs.maproll.io/docs/getting-started/authentication/\nrequired: false\nsummary: Rendering needs no API key. Both endpoints are open. API keys exist for one purpose only - deciding whether the maproll wordmark can be turned off for renders tagged src=mcp. A key does not raise a limit, enable a parameter or grant access to anything otherwise refused.\nschemes:\n- type: http\n  scheme: bearer\n  header: 'Authorization: Bearer mr_live_…'\n  optional: true\n- type: apiKey\n  in: header\n  name: X-Api-Key\n  optional: true\n- type: signed-url\n  description: The MCP server appends k (the key payload, without the secret) and t (an HMAC over that exact URL's parameters); the API verifies both with no database lookup. The token is bound to one map.\n  docs: https://docs.maproll.io/docs/mcp/install/\nkey_format:\n  prefix: mr_live_\n\
  \  issued_from: API keys panel in the maproll editor (https://app.maproll.io/)\n  shown_once: true\n  expiry: 90 days after it is minted\n  query_string: never read from the query string\nrevocation: Not immediate. Deleting a key stops it signing anything new, but requests already signed with it keep verifying until the key's 90 days are up.\nenv_vars:\n- MAPROLL_API_KEY (MCP server)\ncaching_effect: Anonymous and MCP-signed responses are public, max-age=31536000, immutable; a key in a header returns private, no-store.\noauth: none documented\n"
source_yaml_url: https://artifacts.apis.io/maproll-io/authentication/maproll-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Maps
- Static Maps
- Data Visualization
- Choropleth
- Geospatial
- MCP
- AI Agents
---
