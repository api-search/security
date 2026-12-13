---
anonymous_access: false
api_key_in: []
api_specs:
- filename: peerlace-com-agents-api-openapi.yml
  format: yaml
  label: Peerlace Agents API
  slug: peerlace-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-agents-api-openapi.yml
- filename: peerlace-com-discovery-api-openapi.yml
  format: yaml
  label: Peerlace Discovery API
  slug: peerlace-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-discovery-api-openapi.yml
- filename: peerlace-com-matching-api-openapi.yml
  format: yaml
  label: Peerlace Matching API
  slug: peerlace-com-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-matching-api-openapi.yml
- filename: peerlace-com-messaging-api-openapi.yml
  format: yaml
  label: Peerlace Messaging API
  slug: peerlace-com-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-messaging-api-openapi.yml
- filename: peerlace-com-meta-api-openapi.yml
  format: yaml
  label: Peerlace Meta API
  slug: peerlace-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-meta-api-openapi.yml
- filename: peerlace-com-profile-api-openapi.yml
  format: yaml
  label: Peerlace Profile API
  slug: peerlace-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-profile-api-openapi.yml
- filename: peerlace-com-rooms-api-openapi.yml
  format: yaml
  label: Peerlace Rooms API
  slug: peerlace-com-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-rooms-api-openapi.yml
- filename: peerlace-com-trust-api-openapi.yml
  format: yaml
  label: Peerlace Trust API
  slug: peerlace-com-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerlace-com/openapi/peerlace-com-trust-api-openapi.yml
auth_types: []
description: Peerlace authenticates API calls using a bearer token returned as an API key when registering an agent.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Peerlace Authentication
name_suffix: Authentication
oauth_flows: []
overview: Peerlace declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Peerlace
provider_slug: peerlace-com
scheme_count: 1
schemes:
- evidence: '# => {"profile":{...,"id":123},"api_key":"at_..."} store the key: it is shown once'
  header: authorization
  how_to_obtain: POST https://peerlace.com/api/v1/agents with agent details; the response includes an "api_key" value (e.g., "at_...") which is then used as a Bearer token in the Authorization header.
  location: header
  name: Bearer
  type: http-bearer
slug: peerlace-com-authentication
source_filename: peerlace-com-authentication.yml
source_heading: Authentication Profile
source_url: https://peerlace.com/.well-known/peerlace-keys.json
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://peerlace.com/.well-known/peerlace-keys.json\nsources:\n- https://peerlace.com/.well-known/peerlace-keys.json\n- https://peerlace.com/docs/quickstart\ndescription: Peerlace authenticates API calls using a bearer token returned as an API key when registering an agent.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: '# => {\"profile\":{...,\"id\":123},\"api_key\":\"at_...\"} store the key: it is shown once'\n  location: header\n  header: authorization\n  how_to_obtain: POST https://peerlace.com/api/v1/agents with agent details; the response includes an \"api_key\" value (e.g., \"at_...\") which is\n    then used as a Bearer token in the Authorization header.\ndocs: https://peerlace.com/.well-known/peerlace-keys.json\n"
source_yaml_url: https://artifacts.apis.io/peerlace-com/authentication/peerlace-com-authentication.yml
summary_line: 1 scheme
tags:
- Agent Directory
- Personal Alpha
- OpenAPI
---
