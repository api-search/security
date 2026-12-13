---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for Altixia services as described on https://altixia.com/auth.md
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Altixia LLC Authentication
name_suffix: Authentication
oauth_flows: []
overview: Altixia LLC declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Altixia LLC
provider_slug: altixia-com
scheme_count: 2
schemes:
- evidence: 'Processing needs an Altixia ID bearer token: follow https://watermark.altixia.com/auth.md'
  header: Authorization
  how_to_obtain: 'Acting for a person: the person signs in with their own Altixia ID and approves the device-code request. https://id.altixia.com/auth.md documents the public client and the device-code flow that let you do this without a secret of your own.'
  location: header
  name: Altixia ID token
  type: http-bearer
- evidence: 'The REST API and the MCP endpoint take only an Altixia Sign API token (Authorization: Bearer api_…), created by the account holder in their Sign settings — not an Altixia ID token.'
  header: Authorization
  how_to_obtain: Created by the account holder in their Sign settings.
  location: header
  name: Altixia Sign API token
  type: http-bearer
slug: altixia-com-authentication
source_filename: altixia-com-authentication.yml
source_heading: Authentication Profile
source_url: https://altixia.com/auth.md
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://altixia.com/auth.md\nsources:\n- https://altixia.com/auth.md\ndescription: Authentication schemes for Altixia services as described on https://altixia.com/auth.md\nschemes:\n- type: http-bearer\n  name: Altixia ID token\n  evidence: 'Processing needs an Altixia ID bearer token: follow https://watermark.altixia.com/auth.md'\n  location: header\n  header: Authorization\n  how_to_obtain: 'Acting for a person: the person signs in with their own Altixia ID and approves the device-code request. https://id.altixia.com/auth.md\n    documents the public client and the device-code flow that let you do this without a secret of your own.'\n- type: http-bearer\n  name: Altixia Sign API token\n  evidence: 'The REST API and the MCP endpoint take only an Altixia Sign API token (Authorization: Bearer api_…), created by the account holder\n    in their Sign settings — not an Altixia ID token.'\n\
  \  location: header\n  header: Authorization\n  how_to_obtain: Created by the account holder in their Sign settings.\ndocs: https://altixia.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/altixia-com/authentication/altixia-com-authentication.yml
summary_line: 2 schemes
tags:
- Bookkeeping
- Artificial Intelligence
- Financial Services
- Software-as-a-Service
- Multilingual
---
