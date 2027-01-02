---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fileverity-com-analyses-api-openapi.yml
  format: yaml
  label: Fileverity Analyses API
  slug: fileverity-com-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-analyses-api-openapi.yml
- filename: fileverity-com-audio-api-openapi.yml
  format: yaml
  label: Fileverity Audio API
  slug: fileverity-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-audio-api-openapi.yml
- filename: fileverity-com-balance-api-openapi.yml
  format: yaml
  label: Fileverity Balance API
  slug: fileverity-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-balance-api-openapi.yml
- filename: fileverity-com-files-api-openapi.yml
  format: yaml
  label: Fileverity Files API
  slug: fileverity-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-files-api-openapi.yml
- filename: fileverity-com-images-api-openapi.yml
  format: yaml
  label: Fileverity Images API
  slug: fileverity-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-images-api-openapi.yml
- filename: fileverity-com-models-api-openapi.yml
  format: yaml
  label: Fileverity Models API
  slug: fileverity-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-models-api-openapi.yml
- filename: fileverity-com-text-api-openapi.yml
  format: yaml
  label: Fileverity Text API
  slug: fileverity-com-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-text-api-openapi.yml
auth_types: []
description: Authentication schemes for Fileverity API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Fileverity Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fileverity declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Fileverity
provider_slug: fileverity-com
scheme_count: 2
schemes:
- evidence: Every request needs an API key, sent as a bearer token in the Authorization header.
  header: Authorization
  how_to_obtain: Create a key in the Console under API keys; the key is prefixed with fv_live_ or fv_test_ and is used as a bearer token.
  location: header
  name: API key
  type: http-bearer
- evidence: Sign-in OAuth 2.1 with PKCE, or a live API key.
  flows:
  - authorization_code
  how_to_obtain: OAuth 2.1 with PKCE; client registers and uses the authorization server metadata at https://fileverity.com/.well-known/oauth-authorization-server.
  name: MCP OAuth
  scopes:
  - run checks
  - read results
  - offline_access
  type: oauth2
slug: fileverity-com-authentication
source_filename: fileverity-com-authentication.yml
source_heading: Authentication Profile
source_url: https://fileverity.com/en/docs/authentication
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://fileverity.com/en/docs/authentication\nsources:\n- https://fileverity.com/en/docs/authentication\n- https://fileverity.com/en/guides/how-to-spot-a-fake-diploma\n- https://fileverity.com/en/docs/mcp\n- https://fileverity.com/en/docs/quickstart\ndescription: Authentication schemes for Fileverity API\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: Every request needs an API key, sent as a bearer token in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the Console under API keys; the key is prefixed with fv_live_ or fv_test_ and is used as a bearer token.\n- type: oauth2\n  name: MCP OAuth\n  evidence: Sign-in OAuth 2.1 with PKCE, or a live API key.\n  flows:\n  - authorization_code\n  scopes:\n  - run checks\n  - read results\n  - offline_access\n  how_to_obtain: OAuth 2.1 with PKCE; client registers and\
  \ uses the authorization server metadata at https://fileverity.com/.well-known/oauth-authorization-server.\ndocs: https://fileverity.com/en/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/fileverity-com/authentication/fileverity-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Verification
- Documents
- Image
- Audio
---
