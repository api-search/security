---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rest-assured-openapi-generated.yml
  format: yaml
  label: REST Assured API
  slug: rest-assured-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rest-assured/openapi/_ae-authored/rest-assured-openapi-generated.yml
auth_types: []
description: Authentication schemes supported by REST Assured as described on the Authentication documentation page.
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: REST Assured Authentication
name_suffix: Authentication
oauth_flows: []
overview: REST Assured declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: REST Assured
provider_slug: rest-assured
scheme_count: 5
schemes:
- evidence: REST assured also supports several authentication schemes, for example OAuth, digest, certificate, form and preemptive basic authentication.
  header: Authorization
  location: header
  name: Basic authentication
  type: http-basic
- evidence: This will send the basic authentication credential even before the server gives an unauthorized response in certain situations, thus reducing the overhead of making an additional connection.
  header: Authorization
  location: header
  name: Preemptive basic authentication
  type: http-basic
- evidence: Currently only “challenged digest authentication” is supported.
  header: Authorization
  location: header
  name: Digest authentication
  type: other
- evidence: Form authentication is very popular on the internet. It’s typically associated with a user filling out his credentials (username and password) on a webpage and then pressing a login button of some sort.
  location: body
  name: Form authentication
  type: other
- evidence: REST assured also supports several authentication schemes, for example OAuth, digest, certificate, form and preemptive basic authentication.
  name: OAuth
  type: other
slug: rest-assured-authentication
source_filename: rest-assured-authentication.yml
source_heading: Authentication Profile
source_url: https://rest-assured.io/docs/usage/authentication/
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rest-assured.io/docs/usage/authentication/\nsources:\n- https://rest-assured.io/docs/usage/authentication/\n- https://rest-assured.io/docs/getting-started/\n- https://rest-assured.io/docs/usage/setup/\ndescription: Authentication schemes supported by REST Assured as described on the Authentication documentation page.\nschemes:\n- type: http-basic\n  name: Basic authentication\n  evidence: REST assured also supports several authentication schemes, for example OAuth, digest, certificate, form and preemptive basic authentication.\n  location: header\n  header: Authorization\n- type: http-basic\n  name: Preemptive basic authentication\n  evidence: This will send the basic authentication credential even before the server gives an unauthorized response in certain situations, thus\n    reducing the overhead of making an additional connection.\n  location: header\n  header: Authorization\n\
  - type: other\n  name: Digest authentication\n  evidence: Currently only “challenged digest authentication” is supported.\n  location: header\n  header: Authorization\n- type: other\n  name: Form authentication\n  evidence: Form authentication is very popular on the internet. It’s typically associated with a user filling out his credentials (username and\n    password) on a webpage and then pressing a login button of some sort.\n  location: body\n- type: other\n  name: OAuth\n  evidence: REST assured also supports several authentication schemes, for example OAuth, digest, certificate, form and preemptive basic authentication.\ndocs: https://rest-assured.io/docs/usage/authentication/\n"
source_yaml_url: https://artifacts.apis.io/rest-assured/authentication/rest-assured-authentication.yml
summary_line: 5 schemes
tags:
- Functional Testing
- Testing
- Java
- API Testing
- Automation
- Developer Tools
---
