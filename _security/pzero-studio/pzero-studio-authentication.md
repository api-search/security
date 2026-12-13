---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pzero-studio-account-api-openapi.yml
  format: yaml
  label: PZERO Account API
  slug: pzero-studio-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pzero-studio/openapi/pzero-studio-account-api-openapi.yml
- filename: pzero-studio-agent-api-openapi.yml
  format: yaml
  label: PZERO Agent API
  slug: pzero-studio-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pzero-studio/openapi/pzero-studio-agent-api-openapi.yml
- filename: pzero-studio-auth-api-openapi.yml
  format: yaml
  label: PZERO Auth API
  slug: pzero-studio-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pzero-studio/openapi/pzero-studio-auth-api-openapi.yml
- filename: pzero-studio-inference-api-openapi.yml
  format: yaml
  label: PZERO Inference API
  slug: pzero-studio-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pzero-studio/openapi/pzero-studio-inference-api-openapi.yml
- filename: pzero-studio-public-api-openapi.yml
  format: yaml
  label: PZERO Public API
  slug: pzero-studio-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pzero-studio/openapi/pzero-studio-public-api-openapi.yml
- filename: pzero-studio-supply-api-openapi.yml
  format: yaml
  label: PZERO Supply API
  slug: pzero-studio-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pzero-studio/openapi/pzero-studio-supply-api-openapi.yml
auth_types: []
description: Authentication schemes for PZERO API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PZERO Authentication
name_suffix: Authentication
oauth_flows: []
overview: PZERO declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PZERO
provider_slug: pzero-studio
scheme_count: 1
schemes:
- evidence: 'Send Authorization: Bearer pzero_… to chat, image, or video.'
  header: Authorization
  how_to_obtain: Mint an API Key in Studio via the Studio UI and copy the plaintext key.
  location: header
  name: Bearer
  type: http-bearer
slug: pzero-studio-authentication
source_filename: pzero-studio-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.pzero.studio/agents/studio-api-key
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.pzero.studio/agents/studio-api-key\nsources:\n- https://docs.pzero.studio/agents/studio-api-key\n- https://docs.pzero.studio/marketplace/token\n- https://docs.pzero.studio/agents/quickstart\ndescription: Authentication schemes for PZERO API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send Authorization: Bearer pzero_… to chat, image, or video.'\n  location: header\n  header: Authorization\n  how_to_obtain: Mint an API Key in Studio via the Studio UI and copy the plaintext key.\nnote: No OAuth2, apiKey, or other authentication methods are documented on the provided pages.\ndocs: https://docs.pzero.studio/agents/studio-api-key\n"
source_yaml_url: https://artifacts.apis.io/pzero-studio/authentication/pzero-studio-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Marketplace
- Frontier
- Private Models
- Credit
---
