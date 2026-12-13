---
anonymous_access: false
api_key_in: []
api_specs:
- filename: axiomai-openapi-generated.yml
  format: yaml
  label: Axiom.ai API
  slug: axiomai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axiomai/openapi/_ae-authored/axiomai-openapi-generated.yml
auth_types: []
description: 'API requests are authenticated with an API key. The key can be sent in a header (X-API-KEY or Authorization: Bearer) or in the JSON body field "key".'
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Axiom.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Axiom.ai declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Axiom.ai
provider_slug: axiomai
scheme_count: 3
schemes:
- evidence: 'X-API-KEY header (recommended) curl -X POST https://lar.axiom.ai/api/v5/browser/open \ -H "Content-Type: application/json" \ -H "X-API-KEY: your-api-key-here" \ -d ''{}'''
  header: X-API-KEY
  how_to_obtain: Generate an API key from the Dashboard, Code Dashboard, or Live editor as described on the Generate an API key pages.
  location: header
  name: X-API-KEY
  type: apiKey
- evidence: 'Authorization: Bearer header curl -X POST https://lar.axiom.ai/api/v5/browser/open \ -H "Content-Type: application/json" \ -H "Authorization: Bearer your-api-key-here" \ -d ''{}'''
  header: Authorization
  how_to_obtain: Generate an API key from the Dashboard, Code Dashboard, or Live editor as described on the Generate an API key pages.
  location: header
  name: Authorization
  type: http-bearer
- evidence: 'key field in the JSON body curl -X POST https://lar.axiom.ai/api/v3/remaining-runtime \ -H "Content-Type: application/json" \ -d ''{"key": "your-api-key-here"}'''
  how_to_obtain: Generate an API key from the Dashboard, Code Dashboard, or Live editor as described on the Generate an API key pages.
  location: body
  name: key
  type: apiKey
slug: axiomai-authentication
source_filename: axiomai-authentication.yml
source_heading: Authentication Profile
source_url: https://axiom.ai/docs/no-code-tool/release-notes/axiom-version-5-1-0/
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://axiom.ai/docs/no-code-tool/release-notes/axiom-version-5-1-0/\nsources:\n- https://axiom.ai/docs/no-code-tool/release-notes/axiom-version-5-1-0/\n- https://axiom.ai/docs/developer-hub/api/authentication/\n- https://axiom.ai/docs/code/token-generation/\n- https://axiom.ai/docs/no-code-tool/how-it-works/login/credentials/\ndescription: 'API requests are authenticated with an API key. The key can be sent in a header (X-API-KEY or Authorization: Bearer) or in the JSON\n  body field \"key\".'\nschemes:\n- type: apiKey\n  name: X-API-KEY\n  evidence: 'X-API-KEY header (recommended) curl -X POST https://lar.axiom.ai/api/v5/browser/open \\ -H \"Content-Type: application/json\" \\ -H \"X-API-KEY:\n    your-api-key-here\" \\ -d ''{}'''\n  location: header\n  header: X-API-KEY\n  how_to_obtain: Generate an API key from the Dashboard, Code Dashboard, or Live editor as described on the\
  \ Generate an API key pages.\n- type: http-bearer\n  name: Authorization\n  evidence: 'Authorization: Bearer header curl -X POST https://lar.axiom.ai/api/v5/browser/open \\ -H \"Content-Type: application/json\" \\ -H \"Authorization:\n    Bearer your-api-key-here\" \\ -d ''{}'''\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key from the Dashboard, Code Dashboard, or Live editor as described on the Generate an API key pages.\n- type: apiKey\n  name: key\n  evidence: 'key field in the JSON body curl -X POST https://lar.axiom.ai/api/v3/remaining-runtime \\ -H \"Content-Type: application/json\" \\ -d\n    ''{\"key\": \"your-api-key-here\"}'''\n  location: body\n  how_to_obtain: Generate an API key from the Dashboard, Code Dashboard, or Live editor as described on the Generate an API key pages.\ndocs: https://axiom.ai/docs/no-code-tool/release-notes/axiom-version-5-1-0/\n"
source_yaml_url: https://artifacts.apis.io/axiomai/authentication/axiomai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Automation
- No-Code
- Web Scraping
- Artificial Intelligence
---
