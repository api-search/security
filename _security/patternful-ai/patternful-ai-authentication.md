---
anonymous_access: false
api_key_in: []
auth_types: []
description: A personal access token is sent in an Authorization header as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Patternful AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Patternful AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Patternful AI
provider_slug: patternful-ai
scheme_count: 1
schemes:
- evidence: 'Every client needs the same two things: the server address, and the token in an Authorization header.'
  header: Authorization
  how_to_obtain: Create a token on your connections page under Personal access tokens.
  location: header
  name: Bearer
  type: http-bearer
slug: patternful-ai-authentication
source_filename: patternful-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://patternful.ai/plugin/access-tokens
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://patternful.ai/plugin/access-tokens\nsources:\n- https://patternful.ai/plugin/access-tokens\ndescription: A personal access token is sent in an Authorization header as a Bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Every client needs the same two things: the server address, and the token in an Authorization header.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token on your connections page under Personal access tokens.\ndocs: https://patternful.ai/plugin/access-tokens\n"
source_yaml_url: https://artifacts.apis.io/patternful-ai/authentication/patternful-ai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Audio Generation
- Pattern Design
- Company
---
