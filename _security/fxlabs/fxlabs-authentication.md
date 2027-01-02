---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fxlabs-openapi-generated.yml
  format: yaml
  label: APIsec API
  slug: fxlabs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxlabs/openapi/_ae-authored/fxlabs-openapi-generated.yml
auth_types: []
description: Authentication schemes supported by APIsec as documented.
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: APIsec Authentication
name_suffix: Authentication
oauth_flows: []
overview: APIsec declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: APIsec
provider_slug: fxlabs
scheme_count: 4
schemes:
- evidence: APIsec supports API Key, Basic, OAuth 2.0, Bearer Token, HMAC, and multi-step Custom authentication.
  location: header
  name: API Key
  type: apiKey
- evidence: From dropdown select " Basic "
  header: Authorization
  location: header
  name: Basic Authentication
  type: http-basic
- evidence: From dropdown select " Bearer Token "
  header: Authorization
  location: query
  name: Bearer Token
  type: http-bearer
- evidence: Custom Authentication is designed to support complex, multi-step login flows
  name: Custom Authentication
  type: other
slug: fxlabs-authentication
source_filename: fxlabs-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.apisecapps.com/docs/category/authentication
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.apisecapps.com/docs/category/authentication\nsources:\n- https://docs.apisecapps.com/docs/category/authentication\n- https://docs.apisecapps.com/docs/setting-up-auth\n- https://docs.apisecapps.com/docs/api-token\n- https://docs.apisecapps.com/docs/intro\ndescription: Authentication schemes supported by APIsec as documented.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: APIsec supports API Key, Basic, OAuth 2.0, Bearer Token, HMAC, and multi-step Custom authentication.\n  location: header\n- type: http-basic\n  name: Basic Authentication\n  evidence: From dropdown select \" Basic \"\n  location: header\n  header: Authorization\n- type: http-bearer\n  name: Bearer Token\n  evidence: From dropdown select \" Bearer Token \"\n  location: query\n  header: Authorization\n- type: other\n  name: Custom Authentication\n  evidence: Custom Authentication is designed to\
  \ support complex, multi-step login flows\ndocs: https://docs.apisecapps.com/docs/category/authentication\nnote: 2 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/fxlabs/authentication/fxlabs-authentication.yml
summary_line: 4 schemes
tags:
- Company
- API Security
- Application Security
- AppSec
- DevSecOps
- Vulnerability Testing
- OWASP
- Cybersecurity
- Artificial Intelligence
- Agent Skills
---
