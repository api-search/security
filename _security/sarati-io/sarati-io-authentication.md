---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sarati-io-openapi-generated.yml
  format: yaml
  label: Sarati API
  slug: sarati-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sarati-io/openapi/_ae-authored/sarati-io-openapi-generated.yml
auth_types: []
description: Authentication for Sarati API uses API keys presented as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sarati Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sarati declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sarati
provider_slug: sarati-io
scheme_count: 1
schemes:
- evidence: 'Terminal window curl -H " Authorization: Bearer ork_… " http://localhost:8080/api/workflows'
  header: Authorization
  how_to_obtain: The plaintext key is returned once, prefixed ork_, when minted via Settings → Keys → API keys.
  location: header
  name: API Key
  type: http-bearer
slug: sarati-io-authentication
source_filename: sarati-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.sarati.io/agents/api-keys/
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.sarati.io/agents/api-keys/\nsources:\n- https://docs.sarati.io/agents/api-keys/\ndescription: Authentication for Sarati API uses API keys presented as a Bearer token.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Terminal window curl -H \" Authorization: Bearer ork_… \" http://localhost:8080/api/workflows'\n  location: header\n  header: Authorization\n  how_to_obtain: The plaintext key is returned once, prefixed ork_, when minted via Settings → Keys → API keys.\nnote: No OAuth2, apiKey, http-basic, jwt, hmac, mtls, or other authentication schemes are documented on the page.\ndocs: https://docs.sarati.io/agents/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/sarati-io/authentication/sarati-io-authentication.yml
summary_line: 1 scheme
tags:
- Workflow Automation
- Version Control
- Self-Hosted
- open‑core
- MCP client
---
