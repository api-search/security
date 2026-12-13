---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stackbilder-com-openapi-generated.yml
  format: yaml
  label: Stackbilt LLC API
  slug: stackbilder-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackbilder-com/openapi/_ae-authored/stackbilder-com-openapi-generated.yml
auth_types: []
description: Authentication methods for Stackbilt services
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Stackbilt LLC Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stackbilt LLC declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Stackbilt LLC
provider_slug: stackbilder-com
scheme_count: 2
schemes:
- evidence: 'API key — Authorization: Bearer ea_* → validateApiKey() RPC'
  header: Authorization
  how_to_obtain: Generate an API key in the platform; keys use the ea_* prefix.
  location: header
  name: ea_* API key
  type: apiKey
- evidence: OAuth sign-in (GitHub, Google) is handled at auth.stackbilt.dev . On completion, a session cookie is issued and the user is redirected back to the originating platform.
  how_to_obtain: Sign in via the auth.stackbilt.dev OAuth flow.
  name: OAuth 2.1 (GitHub, Google)
  type: oauth2
slug: stackbilder-com-authentication
source_filename: stackbilder-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.stackbilder.com/ecosystem/#authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.stackbilder.com/ecosystem/#authentication\nsources:\n- https://docs.stackbilder.com/ecosystem/#authentication\n- https://docs.stackbilt.dev/ecosystem/#authentication\n- https://docs.stackbilder.com/edge-auth/\n- https://docs.stackbilder.com/edge-auth/\ndescription: Authentication methods for Stackbilt services\nschemes:\n- type: apiKey\n  name: ea_* API key\n  evidence: 'API key — Authorization: Bearer ea_* → validateApiKey() RPC'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in the platform; keys use the ea_* prefix.\n- type: oauth2\n  name: OAuth 2.1 (GitHub, Google)\n  evidence: OAuth sign-in (GitHub, Google) is handled at auth.stackbilt.dev . On completion, a session cookie is issued and the user is redirected\n    back to the originating platform.\n  how_to_obtain: Sign in via the auth.stackbilt.dev OAuth flow.\ndocs: https://docs.stackbilder.com/ecosystem/#authentication\n"
source_yaml_url: https://artifacts.apis.io/stackbilder-com/authentication/stackbilder-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Security
- Platform
- Production
- Services
---
