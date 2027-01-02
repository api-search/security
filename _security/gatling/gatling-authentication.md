---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Gatling Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gatling declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Gatling
provider_slug: gatling
scheme_count: 1
schemes:
- evidence: Basic authentication requires sending credentials (username and password) in the HTTP header.
  header: Authorization
  how_to_obtain: Credentials are provided via a CSV feeder and passed to the .basicAuth() method in the simulation code.
  location: header
  name: basicAuth
  type: http-basic
slug: gatling-authentication
source_filename: gatling-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.gatling.io/guides/use-cases/basic-auth/index.md
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.gatling.io/guides/use-cases/basic-auth/index.md\nsources:\n- https://docs.gatling.io/guides/use-cases/basic-auth/index.md\n- https://docs.gatling.io/ai/server/configuration/model-endpoint/index.md\n- https://docs.gatling.io/reference/administration/api-tokens/index.md\n- https://docs.gatling.io/ai/plugins/assistant/vscode/overview/index.md\nschemes:\n- type: http-basic\n  name: basicAuth\n  evidence: Basic authentication requires sending credentials (username and password) in the HTTP header.\n  location: header\n  header: Authorization\n  how_to_obtain: Credentials are provided via a CSV feeder and passed to the .basicAuth() method in the simulation code.\ndocs: https://docs.gatling.io/guides/use-cases/basic-auth/index.md\n"
source_yaml_url: https://artifacts.apis.io/gatling/authentication/gatling-authentication.yml
summary_line: 1 scheme
tags:
- Load Testing
- Performance Testing
- Testing
- Open Source
- Scala
---
