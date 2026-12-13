---
anonymous_access: false
api_key_in: []
api_specs:
- filename: phasoric-com-openapi-generated.yml
  format: yaml
  label: Phasoric API
  slug: phasoric-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phasoric-com/openapi/_ae-authored/phasoric-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for Phasoric as documented
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Phasoric Authentication
name_suffix: Authentication
oauth_flows: []
overview: Phasoric declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Phasoric
provider_slug: phasoric-com
scheme_count: 4
schemes:
- evidence: Remote interactive MCP clients should use Phasoric's OAuth authorization-code flow.
  flows:
  - authorization_code
  how_to_obtain: Obtain via standard OAuth authorization-code flow with PKCE as described in the documentation.
  name: OAuth authorization-code flow
  type: oauth2
- evidence: 'Send it as:


    Authorization: Bearer bda_…'
  header: Authorization
  how_to_obtain: Create a personal access token in Settings → AI Connections & API.
  location: header
  name: Personal access token
  type: http-bearer
- evidence: 'Handoff creation uses a separate scoped client identity:


    Authorization: Bearer bhc_…'
  header: Authorization
  how_to_obtain: Create a Handoff client credential as part of the Handoff creation process.
  location: header
  name: Handoff client credentials
  type: http-bearer
- evidence: 'You may provide it where supported in the request body/query or through:


    X-Phasoric-Mapping: <mapping-uuid>'
  header: X-Phasoric-Mapping
  how_to_obtain: Obtain the mapping UUID from the Phasoric UI or API.
  location: header
  name: Mapping ID
  type: apiKey
slug: phasoric-com-authentication
source_filename: phasoric-com-authentication.yml
source_heading: Authentication Profile
source_url: https://phasoric.com/developers/authentication
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://phasoric.com/developers/authentication\nsources:\n- https://phasoric.com/developers/authentication\n- https://phasoric.com/developers/authentication.md\n- https://developers.phasoric.com/authentication\n- https://developers.phasoric.com/authentication\ndescription: Authentication schemes for Phasoric as documented\nschemes:\n- type: oauth2\n  name: OAuth authorization-code flow\n  evidence: Remote interactive MCP clients should use Phasoric's OAuth authorization-code flow.\n  flows:\n  - authorization_code\n  how_to_obtain: Obtain via standard OAuth authorization-code flow with PKCE as described in the documentation.\n- type: http-bearer\n  name: Personal access token\n  evidence: 'Send it as:\n\n\n    Authorization: Bearer bda_…'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a personal access token in Settings → AI Connections & API.\n- type: http-bearer\n\
  \  name: Handoff client credentials\n  evidence: 'Handoff creation uses a separate scoped client identity:\n\n\n    Authorization: Bearer bhc_…'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a Handoff client credential as part of the Handoff creation process.\n- type: apiKey\n  name: Mapping ID\n  evidence: 'You may provide it where supported in the request body/query or through:\n\n\n    X-Phasoric-Mapping: <mapping-uuid>'\n  location: header\n  header: X-Phasoric-Mapping\n  how_to_obtain: Obtain the mapping UUID from the Phasoric UI or API.\ndocs: https://phasoric.com/developers/authentication\n"
source_yaml_url: https://artifacts.apis.io/phasoric-com/authentication/phasoric-com-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Artificial Intelligence
- Knowledge Management
- Privacy
- Integration
---
