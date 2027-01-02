---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reversinglabs-openapi-generated.yml
  format: yaml
  label: ReversingLabs API
  slug: reversinglabs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reversinglabs/openapi/_ae-authored/reversinglabs-openapi-generated.yml
- filename: reversinglabs-spectra-assure-portal-public-api-openapi.yml
  format: yaml
  label: ReversingLabs Spectra Assure Portal Public Api API
  slug: reversinglabs-spectra-assure-portal-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reversinglabs/openapi/_original/reversinglabs-spectra-assure-portal-public-api-openapi.yml
auth_types: []
description: Authentication methods published by ReversingLabs for Spectra Analyze and OpenID Connect integration.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ReversingLabs Authentication
name_suffix: Authentication
oauth_flows: []
overview: ReversingLabs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ReversingLabs
provider_slug: reversinglabs
scheme_count: 2
schemes:
- authorize_url: https://auth.example.com/adfs/oauth2/authorize/
  evidence: 'Authorization Endpoint: `https://auth.example.com/adfs/oauth2/authorize/`'
  flows:
  - authorization_code
  how_to_obtain: Configure an OpenID Connect client in the appliance and provide the client identifier and secret (if confidential) as described in the OpenID Connect client configuration.
  name: OpenID Connect
  type: oauth2
- evidence: 'The token received from the Authentication API must be used in the *Authorization* header when sending requests to all other APIs, for example:'
  header: Authorization
  how_to_obtain: Obtain a token via the Authentication API by POSTing username and password to `/api-token-auth/` as described in the Obtain API Authentication Tokens documentation.
  location: header
  name: Spectra Analyze API token
  type: http-bearer
slug: reversinglabs-authentication
source_filename: reversinglabs-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.reversinglabs.com/General/SecurityAndAccessControl/OpenID.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.reversinglabs.com/General/SecurityAndAccessControl/OpenID.md\nsources:\n- https://docs.reversinglabs.com/General/SecurityAndAccessControl/OpenID.md\n- https://docs.reversinglabs.com/SpectraAnalyze/new-ui/api-key.md\n- https://docs.reversinglabs.com/SpectraAnalyze/api-documentation.md\n- https://docs.reversinglabs.com/SpectraAnalyze/api-documentation/tokens.md\ndescription: Authentication methods published by ReversingLabs for Spectra Analyze and OpenID Connect integration.\nschemes:\n- type: oauth2\n  name: OpenID Connect\n  evidence: 'Authorization Endpoint: `https://auth.example.com/adfs/oauth2/authorize/`'\n  flows:\n  - authorization_code\n  authorize_url: https://auth.example.com/adfs/oauth2/authorize/\n  how_to_obtain: Configure an OpenID Connect client in the appliance and provide the client identifier and secret (if confidential) as described\n    in the OpenID\
  \ Connect client configuration.\n- type: http-bearer\n  name: Spectra Analyze API token\n  evidence: 'The token received from the Authentication API must be used in the *Authorization* header when sending requests to all other APIs,\n    for example:'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a token via the Authentication API by POSTing username and password to `/api-token-auth/` as described in the Obtain API\n    Authentication Tokens documentation.\nnote: No API‑key authentication scheme details (e.g., header name or query parameter) are published on the referenced pages; therefore it is not\n  included.\ndocs: https://docs.reversinglabs.com/General/SecurityAndAccessControl/OpenID.md\n"
source_yaml_url: https://artifacts.apis.io/reversinglabs/authentication/reversinglabs-authentication.yml
summary_line: 2 schemes
tags:
- Software Supply Chain Security
- Threat Intelligence
- Malware Analysis
- Cloud Security
---
