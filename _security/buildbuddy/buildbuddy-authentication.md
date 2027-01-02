---
anonymous_access: false
api_key_in: []
api_specs:
- filename: buildbuddy-openapi-generated.yml
  format: yaml
  label: BuildBuddy API
  slug: buildbuddy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildbuddy/openapi/_ae-authored/buildbuddy-openapi-generated.yml
auth_types: []
description: BuildBuddy uses API keys to authenticate Bazel invocations.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: BuildBuddy Authentication
name_suffix: Authentication
oauth_flows: []
overview: BuildBuddy declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BuildBuddy
provider_slug: buildbuddy
scheme_count: 1
schemes:
- evidence: BuildBuddy uses API keys to authenticate Bazel invocations.
  header: x-buildbuddy-api-key
  how_to_obtain: Create a BuildBuddy account, then generate an API key on the Quickstart page or organization settings page.
  location: header
  name: API Key
  type: apiKey
slug: buildbuddy-authentication
source_filename: buildbuddy-authentication.yml
source_heading: Authentication Profile
source_url: https://www.buildbuddy.io/docs/guide-auth/
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.buildbuddy.io/docs/guide-auth/\nsources:\n- https://www.buildbuddy.io/docs/guide-auth/\n- https://www.buildbuddy.io/docs/config-auth/\n- https://www.buildbuddy.io/docs/cli/\n- https://www.buildbuddy.io/docs/introduction/\ndescription: BuildBuddy uses API keys to authenticate Bazel invocations.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: BuildBuddy uses API keys to authenticate Bazel invocations.\n  location: header\n  header: x-buildbuddy-api-key\n  how_to_obtain: Create a BuildBuddy account, then generate an API key on the Quickstart page or organization settings page.\ndocs: https://www.buildbuddy.io/docs/guide-auth/\n"
source_yaml_url: https://artifacts.apis.io/buildbuddy/authentication/buildbuddy-authentication.yml
summary_line: 1 scheme
tags:
- Builds
- CI/CD
- Bazel
- Remote Execution
- Cloud
---
