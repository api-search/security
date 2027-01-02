---
anonymous_access: false
api_key_in: []
api_specs:
- filename: node101-io-openapi-generated.yml
  format: yaml
  label: node101 RPC API
  slug: node101-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node101-io/openapi/_ae-authored/node101-io-openapi-generated.yml
auth_types: []
description: Authentication schemes for node101 RPC
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: node101 RPC Authentication
name_suffix: Authentication
oauth_flows: []
overview: node101 RPC declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: node101 RPC
provider_slug: node101-io
scheme_count: 3
schemes:
- evidence: Every node101 RPC request is authorized by an API key, a 32-character hexadecimal string created in the node101 dashboard.
  how_to_obtain: Created in the node101 dashboard
  location: path
  name: API Key in Path
  type: apiKey
- evidence: Every node101 RPC request is authorized by an API key, a 32-character hexadecimal string created in the node101 dashboard.
  header: X-API-Key
  how_to_obtain: Created in the node101 dashboard
  location: header
  name: X-API-Key Header
  type: apiKey
- evidence: Every node101 RPC request is authorized by an API key, a 32-character hexadecimal string created in the node101 dashboard.
  header: Authorization
  how_to_obtain: Created in the node101 dashboard
  location: header
  name: Authorization Bearer Header
  type: http-bearer
slug: node101-io-authentication
source_filename: node101-io-authentication.yml
source_heading: Authentication Profile
source_url: https://node101.io/en/rpc/docs/authentication
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://node101.io/en/rpc/docs/authentication\nsources:\n- https://node101.io/en/rpc/docs/authentication\n- https://node101.io/en/rpc/docs/api-key-security\ndescription: Authentication schemes for node101 RPC\nschemes:\n- type: apiKey\n  name: API Key in Path\n  evidence: Every node101 RPC request is authorized by an API key, a 32-character hexadecimal string created in the node101 dashboard.\n  location: path\n  how_to_obtain: Created in the node101 dashboard\n- type: apiKey\n  name: X-API-Key Header\n  evidence: Every node101 RPC request is authorized by an API key, a 32-character hexadecimal string created in the node101 dashboard.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Created in the node101 dashboard\n- type: http-bearer\n  name: Authorization Bearer Header\n  evidence: Every node101 RPC request is authorized by an API key, a 32-character hexadecimal string\
  \ created in the node101 dashboard.\n  location: header\n  header: Authorization\n  how_to_obtain: Created in the node101 dashboard\nnote: No OAuth2, JWT, HMAC, MTLS, or other schemes are documented on the provided pages.\ndocs: https://node101.io/en/rpc/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/node101-io/authentication/node101-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Blockchain
- RPC
- Infrastructure
- Developer Tools
- Ethereum
---
