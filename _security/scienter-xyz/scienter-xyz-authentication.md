---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for Scienter API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Scienter Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scienter declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Scienter
provider_slug: scienter-xyz
scheme_count: 1
schemes:
- evidence: 'The hosted API ( https://scienter.xyz/api/v1/* ) and the remote MCP server ( https://scienter.xyz/mcp ) take the same credential: curl -H "Authorization: Bearer sc_YOUR_KEY" \ https://scienter.xyz/api/v1/wallet/0x28C6c06298d514Db089934071355E5743bf21d60/ofac'
  header: Authorization
  how_to_obtain: Get a free key at scienter.xyz/mcp by entering an email; the key arrives by mail. For a paid plan, activate a plan at scienter.xyz/pricing and create the key at scienter.xyz/settings/api.
  location: header
  name: Bearer sc_ key
  type: http-bearer
slug: scienter-xyz-authentication
source_filename: scienter-xyz-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.scienter.xyz/api-reference/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.scienter.xyz/api-reference/authentication\nsources:\n- https://docs.scienter.xyz/api-reference/authentication\n- https://docs.scienter.xyz/first-call\n- https://docs.scienter.xyz/quickstart\ndescription: Authentication schemes for Scienter API\nschemes:\n- type: http-bearer\n  name: Bearer sc_ key\n  evidence: 'The hosted API ( https://scienter.xyz/api/v1/* ) and the remote MCP server ( https://scienter.xyz/mcp ) take the same credential:\n    curl -H \"Authorization: Bearer sc_YOUR_KEY\" \\ https://scienter.xyz/api/v1/wallet/0x28C6c06298d514Db089934071355E5743bf21d60/ofac'\n  location: header\n  header: Authorization\n  how_to_obtain: Get a free key at scienter.xyz/mcp by entering an email; the key arrives by mail. For a paid plan, activate a plan at scienter.xyz/pricing\n    and create the key at scienter.xyz/settings/api.\nnote: No OAuth schemes are documented.\n\
  docs: https://docs.scienter.xyz/api-reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/scienter-xyz/authentication/scienter-xyz-authentication.yml
summary_line: 1 scheme
tags:
- Crypto forensic
- On-chain Evidence
- Litigation Support
---
